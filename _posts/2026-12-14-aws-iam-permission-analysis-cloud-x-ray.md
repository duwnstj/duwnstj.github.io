---
title: "AWS IAM 권한 분석은 왜 어려울까? — Cloud X-Ray 설계 과정에서 발견한 문제"
date: 2026-12-14
categories: [DevOps, Security]
tags: [AWS, IAM, S3, SCP, Cloud X-Ray]
description: "Cloud X-Ray의 IAM 분석을 구상하며 SCP 정보 누락이 권한 판단에 미치는 영향과 불확실한 결과를 설명하는 방법을 살펴봤다."
---

## 들어가며

IAM 역할에 S3 객체를 읽을 권한이 있다고 표시된다. 그런데 AWS에 요청을 보내면 거부된다. 권한 분석 도구가 조직 정책을 읽지 못했다면 이런 일이 생길 수 있다.

Cloud X-Ray에서 AWS IAM을 첫 보안 분석 영역으로 고려하면서, AI 튜터와 정책 평가 원리를 공부했다. 여러 정책이 하나의 요청에 어떻게 적용되는지 살펴보다가 이런 의문이 생겼다. **Cloud X-Ray가 읽어 온 정책과 AWS가 평가하는 정책이 다르면, 어디까지 판단할 수 있을까?**

아래 S3 사례는 이 질문을 살펴보기 위한 가상 시나리오다. 실제 AWS 요청을 실행해 얻은 결과는 없으며, 글에서 다루는 분석 방식은 설계 후보로 남아 있다.

## AWS IAM은 어떻게 권한을 판단할까?

AWS는 요청을 평가할 때 **누가, 어떤 리소스에, 어떤 작업을 요청했는지**를 본다. 같은 `s3:GetObject`라도 요청한 역할이나 대상 객체가 달라지면 적용되는 정책이 달라질 수 있다. 정책에 조건이 있으면 요청이 그 조건을 충족하는지도 확인한다.

IAM 역할의 요청은 기본적으로 거부된다. AWS의 평가 규칙에 따라 필요한 허용이 성립해야 하며, 요청에 적용되는 명시적 `Deny`가 하나라도 있으면 `Allow`보다 우선한다. [AWS IAM 정책 평가 로직](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html)

| 정책 종류 | 하는 일 |
| --- | --- |
| Identity-based Policy | IAM 사용자나 역할에 붙어 작업을 허용하거나 거부한다. |
| Resource-based Policy | S3 버킷 정책처럼 리소스에 붙어 특정 요청 주체의 접근을 허용하거나 거부한다. |
| Permissions Boundary | 자격 증명 기반 정책이 사용자나 역할에 부여할 수 있는 권한의 상한을 정한다. |
| Session Policy | 임시 자격 증명을 발급할 때 전달할 수 있으며, 해당 세션에서 자격 증명 기반 정책으로 얻는 권한을 제한한다. |
| SCP (Service Control Policy) | AWS Organizations 멤버 계정의 사용자나 역할이 사용할 수 있는 권한의 상한을 정한다. |
{: .iam-policy-types }

이 관계를 이해하려면 리소스 정책이 **누구에게** 권한을 주는지도 봐야 한다. 예를 들어 같은 계정의 버킷 정책이 역할 세션에 직접 권한을 주면, 권한 경계나 세션 정책에 해당 작업의 `Allow`가 없어도 그 권한이 적용될 수 있다. 이 경우에도 요청에 적용되는 명시적 `Deny`가 있으면 거부된다. [AWS IAM 정책 유형](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html) · [AWS IAM 정책 평가 로직](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html)

## 정책 정보가 누락되면 어떻게 될까?

조직의 멤버 계정에 있는 IAM 역할이 같은 계정의 S3 객체를 읽는다고 가정했다. 역할에 붙은 정책은 해당 객체의 `s3:GetObject`를 허용하고, 다른 정책이나 요청 조건에도 읽기를 막는 요소가 없다고 두었다. 여기에 계정이 속한 상위 OU(조직 단위)의 SCP가 이 요청에 `Deny`를 적용하면, AWS는 요청을 거부한다. [AWS Organizations SCP 평가](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html)

내가 발견한 문제는 Cloud X-Ray가 그 SCP를 읽지 못했을 때였다. 수집한 정책만 보고 `ALLOW`로 결론 내리면, AWS가 거부할 요청을 읽을 수 있다고 표시하게 된다.

버킷 정책에서 같은 요청에 적용되는 명시적 `Deny`를 이미 확인했다면 어떨까? 이때는 SCP를 읽지 못했어도 `DENY`를 판단할 수 있다. **정책이 누락됐다는 사실만으로 판단 가능 여부가 정해지지는 않는다.** 이미 어떤 근거를 확보했는지에 따라 달라진다. [AWS IAM 정책 평가 로직](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html)

## 정책이 없는 것과 확인하지 못한 것

AI 튜터는 정책의 부재를 확인한 경우와 조회에 실패한 경우를 구분하자고 제안했다. 예를 들어 버킷 정책을 조회해서 정책이 없다는 응답을 받은 경우도 있고, 조회 권한이 부족해 오류를 받은 경우도 있다. 두 경우 모두 손에 들어온 정책 문서는 없지만, 오류를 받았다면 정책이 실제로 있는지는 알 수 없다.

| 수집 상태 | 의미 |
| --- | --- |
| `PRESENT` | 확인 대상 범위에서 정책이 있음을 확인했다. |
| `ABSENT` | 확인 대상 범위에서 정책이 없음을 확인했다. |
| `UNKNOWN` | 조회 실패나 확인 범위 부족으로 정책의 존재 여부를 판단할 수 없다. |

여기서 **확인 대상 범위**가 중요하다. 멤버 계정에 직접 연결된 SCP만 조사했다면, 상위 OU와 조직 루트에서 어떤 SCP가 적용되는지는 여전히 미확인 상태다. [AWS Organizations SCP 평가](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html)

## 수집 상태와 분석 결과를 따로 둔 이유

앞의 세 값은 정책을 어디까지 확인했는지 보여준다. 권한 분석 결과에는 `ALLOW`, `DENY`, `UNKNOWN`을 사용한다. 이 값은 확보한 근거로 특정 요청의 허용 여부를 어디까지 판단할 수 있는지 보여준다.

| 확보한 근거 | `s3:GetObject` 분석 결과 |
| --- | --- |
| 필요한 정책과 조건을 확인했고, AWS 평가 규칙상 요청이 허용된다. | `ALLOW` |
| 버킷 정책에서 요청에 적용되는 명시적 거부를 확인했다. | `DENY` |
| 역할 정책의 허용은 확인했지만, 읽지 못한 SCP에 따라 결론이 달라질 수 있다. | `UNKNOWN` |

같은 `UNKNOWN`이라도 붙는 위치에 따라 뜻이 달라진다. SCP의 수집 상태가 `UNKNOWN`이어도 버킷 정책에서 명시적 거부를 확인했다면 분석 결과는 `DENY`다. 반면 역할 정책의 허용만 확인했고 SCP가 결론을 바꿀 수 있다면, Cloud X-Ray의 분석 결과도 `UNKNOWN`이 된다.

## UNKNOWN을 반환하는 것만으로 충분할까?

여기까지 생각하고 나니 또 다른 의문이 생겼다. 권한을 확인하려고 Cloud X-Ray를 열었는데 다음과 같은 결과를 받는다면, 이 도구를 쓸 이유가 충분할까?

{% highlight json %}
{
  "action": "s3:GetObject",
  "result": "UNKNOWN"
}
{% endhighlight %}

판단을 보류했다는 사실은 알 수 있다. 하지만 역할 정책을 다시 봐야 할지, 버킷 정책을 확인해야 할지, 조직 정책이 빠진 건지 알기 어렵다.

AI 튜터는 어떤 정보가 부족하고, 그 정보가 결론에 어떤 영향을 주며, 다음에 무엇을 확인해야 하는지를 함께 알려주는 방식을 제안했다.

{% highlight json %}
{
  "action": "s3:GetObject",
  "result": "UNKNOWN",
  "reason": "SCP 정책 정보를 수집하지 못해 최종 권한을 판단할 수 없습니다.",
  "potential_impact": "요청 주체에 적용되는 SCP가 해당 작업을 제한할 수 있습니다.",
  "required_information": [
    "요청 주체에 적용되는 SCP 정책 정보"
  ]
}
{% endhighlight %}

이 결과를 받은 사람은 요청 주체가 속한 계정과 상위 OU, 조직 루트의 SCP부터 살펴볼 수 있다. 역할 정책에서 `s3:GetObject`의 허용을 이미 확인했다면, 그 사실도 근거로 남겨 확인 범위를 좁힐 수 있다. 판단을 보류하면 잘못된 결론을 피할 수 있고, 그 이유를 설명하면 사용자가 다음 확인을 이어갈 수 있다고 생각했다.

## 마무리

IAM을 공부하면서 처음에는 여러 정책이 어떻게 합쳐져 하나의 결과를 만드는지 살펴봤다. Cloud X-Ray의 관점에서 생각해 보니 질문이 하나 더 생겼다. **지금 확보한 근거로 어떤 결론까지 말할 수 있을까?** 권한 분석 결과에 판단 근거와 미확인 정보를 함께 보여주는 방식을 고민하게 된 이유다.

이 고민은 정책을 바꿨을 때의 권한도 미리 비교할 수 있을지에 대한 질문으로 이어졌다. 다음 글에서는 변경 전후에 어떤 권한이 달라지는지, 그 차이로 실제 서비스 영향을 어디까지 판단할 수 있는지 다루려 한다.

<style>
  article .content .table-wrapper th,
  article .content .table-wrapper td {
    white-space: normal;
    word-break: keep-all;
    overflow-wrap: anywhere;
  }

  article .content .iam-policy-types :is(th, td):first-child {
    min-width: 8.5rem;
    word-break: normal;
    overflow-wrap: normal;
  }

  article .content figure.highlight pre,
  article .content figure.highlight code {
    white-space: pre-wrap;
    overflow-wrap: anywhere;
  }
</style>
