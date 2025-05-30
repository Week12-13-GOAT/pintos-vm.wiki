# 🧱 ELF 파일의 물리적 구조
## 📄 ELF Header

필드 | 값 | 설명
-- | -- | --
Magic | \x7fELF | ELF 파일 매직 넘버
Class | 32-bit | 32비트 실행 파일
Data | LSB | 바이트 순서가 작은 것부터 저장됨 (리틀 엔디안)
Type | EXEC | 실행 가능한 파일
Machine | i386 | Intel 80386용
Entry Point | 0x08048000 | 프로그램 시작 주소 (요리 시작 지점)
Program Header Offset | 0x34 | Program Header Table 시작 위치
Section Header Offset | 0x1000 | Section Header Table 시작 위치
Program Header Count | 2 | 실행용 정보 2개
Section Header Count | 5 | 섹션 정보 5개

## 📦 Program Header Table (실행 시 메모리 레이아웃 정보)
Index | Type | Virtual Address | File Offset | File Size | Memory Size | 권한 | 설명
-- | -- | -- | -- | -- | -- | -- | --
[0] | LOAD | 0x08048000 | 0x1000 | 4096 B | 4096 B | R-X | 코드 세그먼트 (.text)
[1] | LOAD | 0x08049000 | 0x2000 | 1024 B | 1536 B | RW- | 데이터 + BSS (.data + .bss)

## 📚 Section Header Table (링킹용 정보)
Index | 섹션 이름 | Type | Virtual Address | File Offset | Size | 권한 | 설명
-- | -- | -- | -- | -- | -- | -- | --
0 | .text | PROGBITS | 0x08048000 | 0x1000 | 4096 B | AX | 실제 실행되는 명령어 (코드)
1 | .rodata | PROGBITS | 0x08049000 | 0x2000 | 256 B | A | const 문자열 등 읽기 전용 데이터
2 | .data | PROGBITS | 0x08049100 | 0x2100 | 768 B | WA | 초기화된 전역변수, 전역 배열 등
3 | .bss | NOBITS | 0x08049400 | - | 512 B | WA | 초기값 없는 전역변수들 (0으로 채워짐)
4 | .symtab | SYMTAB | 0x0 | 0x3000 | 1024 B | - | 디버깅을 위한 함수/변수 심볼 정보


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

### 표로 정리

단계 | 함수 | 동작 | 설명
-- | -- | -- | --
1 | filesys_open() | 파일 열기 | ELF 레시피 열기
2 | load() | ELF 헤더 검증 | 레시피 유효성 확인
3 | load_segment() | 세그먼트 매핑 | 필요한 재료별 준비 영역 지정
4 | vm_alloc_page_with_initializer() | Lazy Loading 등록 | 일단 접시에 표시만 해둠 (진짜 재료는 안 가져옴)
5 | process_exec() | 실행 시작 | 요리 시작 (엔트리포인트로 점프)

### ⚠️ 페이지 폴트 발생 시 로딩 과정
사용자가 코드에 접근 (예: 0x08048000)

페이지 폴트 발생

page_fault() 핸들러에서 SPT(Supplemental Page Table)를 확인하여 해당 페이지가 로드되지 않았음을 확인

물리 프레임을 할당하고, ELF 파일에서 해당 데이터를 읽어와 메모리에 로드

페이지 테이블에 매핑하여 사용자 접근 가능하게 설정

### 표로 정리
단계 | 발생 위치 | 처리 함수 | 동작
-- | -- | -- | --
1 | 사용자 코드 접근 | page_fault() | 페이지 폴트 발생
2 | 예외 핸들러 | vm_try_handle_fault() | SPT 확인
3 | VM 시스템 | vm_do_claim_page() | 프레임 할당
4 | 페이지 초기화 | uninit_initialize() | uninit → 실페이지
5 | 파일 로딩 | lazy_load_segment() | 진짜 재료 꺼내기
6 | 페이지 테이블 | pml4_set_page() | 주소 연결

