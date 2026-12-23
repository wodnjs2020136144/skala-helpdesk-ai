# 학교 규정 상담 AI

학생이 물으면 학교 규정을 찾아 출처와 함께 답합니다. 본인 학적을 조회하고 수강철회도 접수합니다.

SKALA Spring AI 종합 실습 · 2인 팀 · 2026.08

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img src="docs/architecture.png" alt="학생의 질문이 인증을 거쳐 Spring AI로 가고, pgvector에서 규정 조각을 찾아 OpenAI로 답하는 구조">
</picture>

## 역할

| 박성우 | 황재원 |
|---|---|
| 인증과 권한, 업무 API, 학적 조회와 철회 접수 도구, 감사 기록, 평가 문항 | 문서 정리, 규정 검색, 답변, 대화 기억, 토큰 계측, 모델 장애 대비 |

서로의 PR을 리뷰했습니다. 자세한 분담은 [분업 역할표](docs/분업-역할표.md)에 있습니다.

## 고친 문제

| 문제 | 원인 | 고친 것 |
|---|---|---|
| 규정에 없는 "최대 26학점"이라고 답함 | 옛 예외 조항이 본문과 섞이고, 머리말이 정답 조항을 끊음 | 본문과 옛 조항을 가르고 머리말과 꼬리말을 지움 |
| 지시문을 숨긴 가짜 문서가 출처로 표시됨 | 사용자 입력만 검사하고 문서는 검사하지 않음 | 문서 전체를 검사해 검색에서 뺌 |
| 답변이 중간에 끊기면 다음 질문을 이해하지 못함 | 끊긴 답이 대화 기억에 저장되지 않음 | 오류와 연결 끊김을 나눠 기억을 복구함 |

팀의 첫 평가는 75%였고, 마지막 평가에서 20문항을 모두 통과했습니다.

## 실행

JDK 21, Docker, OpenAI API 키가 필요합니다.

```bash
docker compose up -d
export OPENAI_API_KEY="sk-..."
./gradlew bootRun
```

```bash
curl -u 2021001:student localhost:8080/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"question":"졸업 학점 요건이 어떻게 돼요?","sessionId":"s1"}'
```

API 문서는 <http://localhost:8080/swagger-ui.html>에 있습니다. 5432 포트를 이미 쓰고 있으면 `HELPDESK_POSTGRES_PORT`와 `SPRING_DATASOURCE_URL`로 바꿉니다.

## 시험

```bash
./gradlew build          # 135개, API 키 없이 실행
./gradlew goldenSetTest  # 20문항 평가, API 키와 pgvector 필요
```

## 한계

- 평가는 핵심 문구를 글자로 맞춰 봅니다. 마지막 실행 바로 앞 세 번은 표현 차이로 한 문항씩 떨어졌습니다.
- 학적 데이터는 예시이고, 수강철회는 접수까지만 합니다. 승인은 관리자가 합니다.

자세한 구현과 검증 기록은 [보고서](docs/보고서.md)에 있습니다.
