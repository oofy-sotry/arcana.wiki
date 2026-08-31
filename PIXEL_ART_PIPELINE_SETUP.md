# 로컬 픽셀아트 애니메이션 파이프라인 — 구축 가능 여부 진단 (2026-08-31)

> 목적: 사용자가 만들어 전달한 원본 이미지를 (1) 도트화하고 (2) 그 도트 이미지를
> 기준으로 걷기/공격 등 **포즈가 바뀐 연속 프레임**을 생성하기 위해, 로컬 컴퓨터에
> ComfyUI + Stable Diffusion(SDXL) + ControlNet + IP-Adapter + 픽셀아트 LoRA 조합을
> 구축할 수 있는지 **어떤 컴퓨터에서든 바로 확인**할 수 있게 만든 체크리스트다.
>
> 이 문서는 "왜 이 방식이 필요한가"는 다루지 않는다 — 결론만 말하면, 프롬프트만으로
> 그리는 일반 이미지 생성(txt2img)은 프레임마다 캐릭터가 미묘하게 달라져서 스프라이트
> 용도에 안 맞고, 원본 이미지를 기준으로 포즈만 바꾸는 img2img + ControlNet(포즈 지정)
> + IP-Adapter(캐릭터 정체성 유지) 조합이 필요하다.

---

## 1. 먼저 확인: GPU가 있는가

이 파이프라인은 **로컬 GPU가 사실상 필수**다. CPU로도 이론상 돌아가지만 SDXL 기준
이미지 1장에 수 분~수십 분이 걸려 실용성이 없다.

### OS별 진단 명령어

**Windows (PowerShell 또는 CMD)**
```powershell
nvidia-smi
```
`'nvidia-smi'은(는) 내부 또는 외부 명령... 이 아닙니다` 가 뜨면 NVIDIA GPU가 없거나
드라이버 미설치. 이 경우 `dxdiag` 실행 → Display 탭에서 실제 그래픽 장치명 확인
(가상머신이면 "Microsoft Basic Display Adapter", "VMware SVGA 3D" 등으로 표시됨).

**Linux**
```bash
lspci | grep -iE 'vga|3d|display'
nvidia-smi        # NVIDIA
rocminfo | head -5  # AMD (ROCm 설치 시)
```

**macOS**
```bash
system_profiler SPDisplaysDataType
```
Apple Silicon(M1~M4)은 그 자체가 GPU 내장이라 별도 확인 없이 통합 GPU로 사용 가능.

### 판정표

| 감지 결과 | VRAM(또는 통합메모리) | 판정 | 비고 |
|---|---|---|---|
| NVIDIA GPU | 8GB 이상 | ✅ 완전 지원 | SDXL + pixel-art-xl LoRA + ControlNet + IP-Adapter 전체 파이프라인 가능 |
| NVIDIA GPU | 4~8GB | ⚠️ 제한적 | SDXL 대신 SD1.5 기반 픽셀아트 모델 사용 권장, low-vram 옵션 필요 |
| AMD GPU (Linux, ROCm) | 8GB 이상 | ⚠️ 가능하나 설정 까다로움 | ROCm은 리눅스 전용, 윈도우는 DirectML로 대체(더 느림) |
| Apple Silicon (M1~M4) | 통합메모리 16GB 이상 | ⚠️ 가능하나 느림 | MPS 백엔드, CUDA 대비 생성 속도 낮음 |
| GPU 없음 / 가상 그래픽 어댑터(VMware SVGA, VirtualBox, Microsoft Basic Display Adapter 등) | - | ❌ 불가 | CPU 전용 생성은 비현실적으로 느림 → 클라우드 GPU(Google Colab 무료 티어) 또는 상용 SaaS 툴(Retro Diffusion 등)로 대체 검토 |

**이 판정에서 "❌ 불가"가 나오면 여기서 멈춘다** — 아래 2번 이후 단계는 무의미하다.

---

## 2. GPU가 있다면: 필요 소프트웨어/모델

| 구성 요소 | 용도 | 비고 |
|---|---|---|
| Python 3.10 이상 | 실행 환경 | |
| Git | ComfyUI 클론 | |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | 파이프라인 실행기 | 노드 기반 UI |
| SDXL base 체크포인트 | 기반 모델 | 약 6~7GB |
| [nerijs/pixel-art-xl](https://huggingface.co/nerijs/pixel-art-xl) LoRA | 도트 스타일 부여 | 트리거 단어 불필요, 프롬프트에 "pixel" 포함 권장 |
| ControlNet (SDXL, OpenPose) | 포즈 지정 | 원본 이미지의 포즈를 스켈레톤으로 뽑아 새 포즈 유도 |
| IP-Adapter (SDXL) | 캐릭터 정체성 유지 | 원본 이미지의 외형/색을 새 프레임에도 유지 |

디스크 여유 공간 15~20GB 이상 권장 (체크포인트 + LoRA + ControlNet + IP-Adapter 합산).

---

## 3. 알아둬야 할 한계

프레임 간 일관성(같은 캐릭터가 걷기 4프레임 내내 똑같이 보이는 것)은 2026년 기준으로도
**완전히 해결된 문제가 아니다** — ControlNet + IP-Adapter를 같이 써도 시드 고정, 컨트롤넷
강도 조정 등 시행착오가 필요하다. "한 번에 깔끔한 스프라이트 시트가 나온다"는 기대는
낮추고 시작하는 게 좋다.

---

## 4. 진단 기록

| 날짜 | 컴퓨터 | 감지된 그래픽 장치 | 판정 |
|---|---|---|---|
| 2026-08-31 | 개발 머신(가상머신) | VMware SVGA II Adapter (`nvidia-smi`/`rocminfo` 명령어 자체 없음) | ❌ 불가 |

새 컴퓨터에서 이 문서로 확인할 때마다 위 표에 행을 추가해 기록한다.

---

**관련 문서:** [[ASSET_SPEC]] (그래픽 에셋 전체 스펙) · [[Characters]] / [[Monsters]] (원본 이미지 규칙)
