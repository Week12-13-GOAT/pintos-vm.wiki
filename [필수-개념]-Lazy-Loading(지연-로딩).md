# 📌 Lazy Loading이란?
**Lazy Loading(지연 로딩)** 이란, <br>
**프로그램에서 필요한 데이터나 코드를 실제로 "접근할 때까지" 로딩하지 않고 미뤄두는 전략**을 말합니다.

즉, <br>
"지금 당장 안 쓰는 데이터는 굳이 메모리에 올릴 필요가 없다. <br>
나중에 진짜 쓰게 되면 그때 로딩하자." <br>
라는 매우 게으르지만 효율적인 방식입니다. <br>

# 💡 왜 Lazy Loading을 사용할까?
운영체제에서 Lazy Loading을 사용하는 이유는 다음과 같습니다:

**1. 메모리 절약**
* 프로그램 전체를 한꺼번에 메모리에 올리면 불필요한 낭비가 발생
* 실제로 사용되는 코드/데이터만 메모리에 적재하면 효율적

**2. 빠른 실행 시작**
* 전체 데이터를 다 읽을 필요가 없으므로 실행 시작이 빠름


**3. 페이지 단위 메모리 관리와 궁합이 좋음**
* 운영체제는 메모리를 페이지 단위로 관리하므로, 특정 페이지에 접근했을 때만 적재하면 자연스럽게 동작

**4. 디스크 I/O 최소화**
* 안 쓰는 데이터는 디스크에 계속 둬도 되므로, 불필요한 디스크 읽기 감소

# 🛠 Pintos에서 Lazy Loading은 어떻게 동작할까?
Pintos에서의 Lazy Loading은 ELF 파일을 실행할 때 사용됩니다.

**기본 아이디어:<br>**
* 프로그램 실행 시 load_segment()에서 **모든 데이터를 메모리에 즉시 복사하지 않음**

* 대신, 각 세그먼트 정보를 uninit_page로 등록해 둠

* 해당 주소에 **실제로 접근**했을 때 **페이지 폴트 발생**

* 그때 **lazy_load_segment()** 를 호출해서 **디스크에서 데이터를 메모리에 로딩**

# 🧬 Pintos Lazy Loading 동작 흐름
1. process_exec() 호출
2. ELF 헤더 파싱
3. load_segment() 호출
   → vm_alloc_page_with_initializer() 사용
   → lazy_load_segment 함수 포인터와 보조 데이터(aux) 등록
4. 프로그램 실행 시작 (하지만 아직 메모리에 올라온 건 없음)
5. 특정 주소 접근 → page fault 발생
6. page fault handler → lazy_load_segment 호출
7. 디스크에서 실제 데이터 읽어 메모리로 적재
8. 해당 페이지가 이제 유효해짐

# 🔧 관련 함수 요약
함수 이름 | 설명
-- | --
vm_alloc_page_with_initializer() | 페이지에 로딩 전략 및 초기화 함수 등록
lazy_load_segment() | 디스크에서 데이터를 읽어 메모리에 복사
load_segment() | 기존 즉시 로딩 방식에서 lazy 방식으로 변경
page_fault() | 접근 시 page fault → lazy loader 호출
uninit_initialize() | 초기화되지 않은 페이지 생성 및 lazy 전략 연결

# 📚 비유: 도서관에서 책 빌리기
> 전체 책을 미리 집으로 가져올 필요는 없다. <br>
> 진짜 읽고 싶은 책이 생기면, 그때 가서 도서관에서 빌리면 된다.

이처럼 운영체제도

> "프로그램 전체를 메모리에 올리는 건 낭비야. <br>
> 진짜 그 코드나 데이터를 쓰게 될 때, 그때 메모리에 올리자!" <br>
> 라는 철학으로 동작하는 것입니다.

# 🔄 JPA의 Lazy Loading과의 비교
운영체제뿐 아니라, 웹 백엔드 분야(JPA)에서도 Lazy Loading은 자주 사용됩니다.
둘은 분야는 다르지만, **"필요할 때까지 로딩하지 않는다"** 는 핵심 철학은 똑같습니다.
비교 항목 | Pintos / 운영체제 | JPA / 백엔드
-- | -- | --
적용 대상 | 프로그램 실행 파일의 코드/데이터 (ELF) | 연관된 엔티티 데이터 (예: 회원 → 주문목록)
언제 로딩? | 접근 시 page fault 발생 → lazy_load_segment 실행 | getter 호출 시 → 쿼리 실행 (SQL)
이점 | 메모리 절약, 빠른 실행, I/O 감소 | DB 트래픽 절감, 성능 최적화
예시 함수/구조 | vm_alloc_page_with_initializer(), lazy_load_segment() | @OneToMany(fetch = FetchType.LAZY)
결과 | 필요한 페이지만 메모리에 올림 | 필요한 엔티티만 쿼리로 불러옴

