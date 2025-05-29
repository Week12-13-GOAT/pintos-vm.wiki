<html>
<body>
<!--StartFragment--><h2>📌 비트맵(bitmap)이란?</h2>
<ul>
<li>비트맵은 각 비트를 <code>0</code> 또는 <code>1</code>로 설정하여 <strong>어떤 자원이 사용 중인지 아닌지를 추적</strong>하는 구조야.</li>
<li>예: 페이지 프레임, 스왑 슬롯 등.</li>
<li>장점: 공간이 매우 작고 빠르게 상태 추적 가능.</li>
</ul>
<hr>
<h2>📁 구조체 정의</h2>
<pre><code class="language-c">struct bitmap {
    size_t bit_cnt;     // 전체 비트 수
    elem_type *bits;    // 실제 비트를 저장하는 배열 (unsigned long *)
};

</code></pre>
<hr>
<h2>🛠️ 비트맵 생성 및 소멸</h2>
<h3>1. <code>bitmap_create(size_t bit_cnt)</code></h3>
<ul>
<li>
<p><code>bit_cnt</code>개의 비트를 가진 비트맵을 동적으로 생성.</p>
</li>
<li>
<p>모든 비트를 0(false)으로 초기화.</p>
</li>
<li>
<p><strong>사용 예시:</strong></p>
<pre><code class="language-c">struct bitmap *bm = bitmap_create(1024);  // 1024개의 비트 생성

</code></pre>
</li>
</ul>
<h3>2. <code>bitmap_create_in_buf(...)</code></h3>
<ul>
<li>외부에서 준비된 메모리 버퍼 위에 비트맵을 생성.</li>
<li>커널이나 디스크에서 저장공간을 고정적으로 할당할 때 사용.</li>
</ul>
<h3>3. <code>bitmap_destroy(struct bitmap *b)</code></h3>
<ul>
<li><code>malloc()</code>으로 만든 비트맵을 메모리에서 해제.</li>
</ul>
<hr>
<h2>🎯 단일 비트 조작</h2>
<h3>1. <code>bitmap_set(struct bitmap *b, size_t idx, bool value)</code></h3>
<ul>
<li><code>idx</code>번째 비트를 <code>value(true or false)</code>로 설정.</li>
</ul>
<h3>2. <code>bitmap_mark(...)</code>, <code>bitmap_reset(...)</code>, <code>bitmap_flip(...)</code></h3>
<ul>
<li>각각 해당 비트를 1로 설정, 0으로 초기화, 0&lt;-&gt;1 전환.</li>
<li>이 함수들은 원자적(atomic) 연산으로, 동시성 환경에서 안전함.</li>
</ul>
<h3>3. <code>bitmap_test(struct bitmap *b, size_t idx)</code></h3>
<ul>
<li><code>idx</code>번째 비트가 1인지 확인.</li>
</ul>
<hr>
<h2>🔁 여러 비트 조작</h2>
<h3>1. <code>bitmap_set_all(b, true/false)</code></h3>
<ul>
<li>전체 비트를 1 또는 0으로 초기화.</li>
</ul>
<h3>2. <code>bitmap_set_multiple(b, start, cnt, value)</code></h3>
<ul>
<li><code>start</code>부터 <code>cnt</code>개 비트를 value로 설정.</li>
</ul>
<h3>3. <code>bitmap_count(b, start, cnt, value)</code></h3>
<ul>
<li>지정된 범위 내에서 value(0 or 1)인 비트의 개수 반환.</li>
</ul>
<h3>4. <code>bitmap_contains(...)</code></h3>
<ul>
<li>범위 내에 특정 값의 비트가 있는지 여부를 반환.</li>
</ul>
<h3>5. <code>bitmap_any / none / all(...)</code></h3>
<ul>
<li><code>any</code>: 하나라도 true면 true</li>
<li><code>none</code>: 모두 false면 true</li>
<li><code>all</code>: 모두 true면 true</li>
</ul>
<hr>
<h2>🔍 비트 검색 및 예약</h2>
<h3>1. <code>bitmap_scan(b, start, cnt, value)</code></h3>
<ul>
<li><strong><code>start</code>부터 <code>cnt</code>개 연속된 비트가 모두 <code>value</code>인 첫 인덱스를 반환.</strong></li>
<li>없으면 <code>BITMAP_ERROR</code> 반환.</li>
<li>주로 <strong>빈 슬롯</strong> 찾을 때 사용.</li>
</ul>
<pre><code class="language-c">size_t idx = bitmap_scan(b, 0, 1, false);  // 빈 비트 하나 찾기

</code></pre>
<h3>2. <code>bitmap_scan_and_flip(...)</code></h3>
<ul>
<li>위에서 찾은 연속된 비트를 <strong>한꺼번에 반전</strong>시킴 (0→1 또는 1→0)</li>
<li>보통 할당하면서 동시에 비트를 예약할 때 사용</li>
</ul>
<pre><code class="language-c">size_t slot = bitmap_scan_and_flip(b, 0, 1, false);  // 사용 가능한 비트를 찾아서 할당

</code></pre>
<hr>
<h2>💾 파일 입출력 지원 (<code>FILESYS</code>)</h2>
<h3>1. <code>bitmap_read(b, file)</code></h3>
<ul>
<li>파일에서 비트맵 상태를 읽어옴</li>
</ul>
<h3>2. <code>bitmap_write(b, file)</code></h3>
<ul>
<li>비트맵을 파일에 저장</li>
</ul>
<blockquote>
<p>이건 파일 시스템이나 스왑 디스크 상태를 복원/저장할 때 사용</p>
</blockquote>
<hr>
<h2>🔍 디버깅</h2>
<h3><code>bitmap_dump(b)</code></h3>
<ul>
<li>비트맵 상태를 16진수로 출력. 디버깅할 때 유용</li>
</ul>
<hr>
<h2>✅ 실제 사용 예시 (Pintos 기준)</h2>
<h3>1. <strong>프레임 테이블</strong></h3>
<ul>
<li>유저 프로세스에 할당된 물리 페이지 관리</li>
</ul>
<pre><code class="language-c">struct bitmap *frame_bitmap = bitmap_create(NUM_FRAMES);
size_t f = bitmap_scan_and_flip(frame_bitmap, 0, 1, false);
void *frame = paddr_to_vaddr(f * PGSIZE);  // 물리 주소로 변환

</code></pre>
<h3>2. <strong>스왑 테이블</strong></h3>
<ul>
<li>디스크에 있는 스왑 슬롯 관리</li>
</ul>
<pre><code class="language-c">struct bitmap *swap_bitmap = bitmap_create(SWAP_SLOT_COUNT);

// 스왑 아웃할 때
size_t slot = bitmap_scan_and_flip(swap_bitmap, 0, 1, false);

// 스왑 해제할 때
bitmap_reset(swap_bitmap, slot);

</code></pre>
<hr>
<h2>🧠 요약</h2>

함수 | 기능 | 사용 시기
-- | -- | --
bitmap_create | 비트맵 생성 | 초기화 시
bitmap_scan | 연속된 비트 검색 | 빈 슬롯 찾기
bitmap_mark/reset | 개별 비트 설정/해제 | 슬롯 할당/반납
bitmap_set_multiple | 여러 비트 일괄 설정 | 초기화 또는 빠른 예약
bitmap_count/any/all | 상태 검사 | 통계 or 검사
bitmap_write/read | 파일 저장/복구 | Filesys, Swap 복원


<hr>
<!-- notionvc: 1cda07fd-a47e-40cd-9e05-e43f0be161de --><!--EndFragment-->
</body>
</html>