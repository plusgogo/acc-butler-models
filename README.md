# acc-butler-models

ACC 집사(로컬 LLM)가 처음 실행할 때 내려받는 모델 파일을 배포하는 저장소입니다.

## kanana-Q4_K_M.gguf

- 원본 모델: [kakaocorp/kanana-1.5-2.1b-instruct-2505](https://huggingface.co/kakaocorp/kanana-1.5-2.1b-instruct-2505) (리비전 `7df4bc35ccd610e451809d7106e1c3cf82bfd44c`)
- 원본 저작권: Kakao Corp.
- 라이선스: Apache License 2.0 (이 저장소의 `LICENSE`는 원본 모델에 포함된 라이선스 파일입니다)
- 변환: llama.cpp b12939 `convert_hf_to_gguf` → `Q4_K_M` 양자화. 가중치 외 내용은 수정하지 않았습니다.
- 크기: 1522796768 바이트
- SHA-256: `7c1335d00981395d2bfea0ccc898c7e61b73f4c558255d4e19e53e26cd51d013`

파일은 릴리스 [`kanana-1.5-2.1b-q4km-v1`](https://github.com/plusgogo/acc-butler-models/releases/tag/kanana-1.5-2.1b-q4km-v1)에 있습니다. ACC는 받은 파일을 위 SHA-256과 대조한 뒤에만 사용합니다.
