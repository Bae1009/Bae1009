### 배성경 · AI Engineer (LLM Serving / MLOps)

LLM·STT 모델을 실제 서비스로 올리고, 성능을 재고, 학습 결과를 검증하는 일을 합니다.

- 가속기(GPU·NPU) 위 LLM 서빙 구성과 동시 사용자 기준 성능 측정
- RAG 챗봇용 LoRA 파인튜닝과 규칙 기반 평가
- GCP 이벤트 기반 STT 파이프라인 설계 (필요할 때만 GPU 기동)
- 저장소마다 GitHub Actions CI(테스트·Docker 빌드·벤치마크 스모크 테스트) 구성

#### Projects

| Repo | 내용 |
|---|---|
| [llm-serving-bench](https://github.com/Bae1009/llm-serving-bench) | OpenAI 호환 LLM 서버에 동시 사용자 수를 늘려 가며 TTFT·TPOT·처리량을 재고, 첫 토큰 전/후 시간 비중으로 병목을 찾는 벤치마크 |
| [rag-finetune-eval](https://github.com/Bae1009/rag-finetune-eval) | 출처 인용·근거 없으면 거절 형식을 LoRA로 학습하고, LLM 심판 없이 규칙으로 채점. 학습·평가 데이터 중복 시 학습 차단 |
| [event-driven-stt-gcp](https://github.com/Bae1009/event-driven-stt-gcp) | Signed URL 업로드 → Eventarc → Cloud Run GPU 워커. 중복 이벤트는 한 번만 처리, 실패 시 재시도 후 종료 |

Python · PyTorch · vLLM · Hugging Face (TRL/PEFT) · FastAPI · Docker · Kubernetes · GCP · GitHub Actions · Jenkins
