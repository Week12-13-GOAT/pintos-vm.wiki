# 🧱 ELF 파일의 물리적 구조
## 📄 ELF Header
필드 | 값 | 설명
-- | -- | --
Magic | \x7fELF | ELF 파일 매직 넘버
Class | 32-bit | 32비트 실행 파일
Entry Point | 0x08048000 | 실행 시작 주소
Program Header Offset | 0x34 | 프로그램 헤더 테이블 위치
Section Header Offset | 0x1000 | 섹션 헤더 테이블 위치

## 📦 Program Header Table (실행 시 메모리 레이아웃 정보)
Index | Type | Virtual Address | File Offset | 크기 | 권한
-- | -- | -- | -- | -- | --
[0] | LOAD | 0x08048000 | 0x1000 | 4096 B | R-X (읽기+실행)
[1] | LOAD | 0x08049000 | 0x2000 | 1024 B | RW- (읽기+쓰기)

# ⚙️ 섹션 내용 요약
## 📚 Section Header Table (링킹용 정보)
Index | 섹션 이름 | File Offset | Size | 설명
-- | -- | -- | -- | --
[0] | .text | 0x1000 | 4096 B | 프로그램 코드 섹션
[1] | .data | 0x2000 | 1024 B | 초기화된 전역 변수 섹션
[2] | .bss | 0 | 512 B | 초기화되지 않은 전역 변수 (런타임 시 메모리만 할당됨)

# 🧠 Pintos에서의 ELF 로딩 과정
## 1️⃣ ELF 파일 읽기 및 파싱
파일 시스템에서 ELF 파일을 읽음

ELF Header를 파싱하여 Magic Number, Entry Point, Program Header Offset 등을 확인

## 2️⃣ 가상 메모리 페이지 할당 (Lazy Loading)
load_segment() 함수에서 각 세그먼트에 대해 가상 메모리 페이지를 할당하되, 실제로는 로드하지 않음

페이지 폴트가 발생할 때 해당 페이지를 로드하는 방식으로 구현

## 3️⃣ 프로그램 실행 시작
Entry Point로 점프하여 프로그램 실행 시작

예: 0x08048000에서 main() 함수 호출

### ⚠️ 페이지 폴트 발생 시 로딩 과정
사용자가 코드에 접근 (예: 0x08048000)

페이지 폴트 발생

page_fault() 핸들러에서 SPT(Supplemental Page Table)를 확인하여 해당 페이지가 로드되지 않았음을 확인

물리 프레임을 할당하고, ELF 파일에서 해당 데이터를 읽어와 메모리에 로드

페이지 테이블에 매핑하여 사용자 접근 가능하게 설정
