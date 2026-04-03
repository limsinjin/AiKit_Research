# AiKit
> ** Local AI** : 저사양 환경에서도 구동 가능한 나만의 AI 엔진


### **1. LLM (Large Language Model) Inference System**
* **시스템:** `llama-cpp-python` (CUDA 12.x / v13.2 기반 하드웨어 가속)
* **주요 기능:**
    * NVIDIA RTX-5050 (8GB/45W) 최적화 로컬 추론
    * CUDA, Vulkan, OpenBLAS 등 하드웨어별 가속 라이브러리 지원    

### **2. Visual Synthesis System**
* **시스템:** `stable-diffusion-cpp-python` (SD_CUDA 가속)
* **주요 기능:**
    * llama.cpp 계열로 로컬 GPU 자원을 활용한 실시간 이미지 생성    

### **3. RAG (Retrieval-Augmented Generation) & Asset Intelligence**
* **시스템:** `pdfplumber`, `python-docx`, `python-pptx`, `openpyxl`, `olefile`, `watchdog`
* **주요 기능:**
    * **문서 분석:** PDF, Word, PPT, Excel 등 다양한 오피스 파일 데이터 추출
    * **실시간 감지:** `watchdog`을 통한 로컬 파일 시스템 변경 실시간 모니터링 및 인덱싱
    * **비정형 데이터 구조화:** OLE 및 바이너리 파일 분석을 통한 지식 베이스 구축

### **4. Web Search & Integration System**
* **시스템:** `ddgs` (DuckDuckGo Search), `requests`, `aiohttp`
* **주요 기능:**
    * **실시간 웹 검색:** DuckDuckGo 기반의 개인정보 보호 검색 및 데이터 수집
    * **비동기 통신:** `aiohttp` 기반의 고속 웹 크롤링 및 외부 API 연동

### **5. Audio & Translation System**
* **시스템:** `faster_whisper`, `ctranslate2`
* **주요 기능:**
    * **STT (Speech-to-Text):** `faster_whisper` 엔진을 통한 고속 음성 인식
    * **다국어 번역:** `ctranslate2` 기반의 저지연 신경망 기계 번역

### **6. Core Infrastructure & Utility**
* **시스템:** `FastAPI`, `uvicorn`, `psutil`, `nvidia-ml-py`, `opencv-python`
* **주요 기능:**
    * **백엔드 서버:** FastAPI 기반의 고성능 비동기 API 엔드포인트 제공
    * **리소스 모니터링:** 시스템(CPU/RAM) 및 GPU(NVIDIA-SMI) 상태 실시간 트래킹
    * **시각 처리:** OpenCV를 활용한 이미지 데이터 전처리 및 분석

### **7. Build & Distribution System**
* **시스템:** `nuitka`, `zstandard`, `Visual Studio 18 2026 Build Tools`
* **주요 기능:**
    * 파이썬 인터프리터 없이 실행 가능한 단일 바이너리 컴파일 (Nuitka)
    * 고효율 압축 알고리즘(Zstandard)을 적용한 배포 최적화
    * Windows 환경 최적 전처리기(`Zc:preprocessor`) 옵션 적용 빌드
