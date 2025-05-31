<html>
<body>
<!--StartFragment--><html><head></head><body><p><code inline="">disk.c</code>는 Pintos에서 ATA 디스크(일반적으로 IDE 디스크)를 제어하기 위한 인터페이스를 제공합니다. 다음은 주요 함수들의 <strong>용도</strong>와 <strong>사용 방법</strong>에 대한 상세 설명입니다.</p>
<hr>
<h2>📦 전체 구조</h2>
<ul>
<li>
<p><code inline="">disk</code>는 실제 하드 디스크 하나를 추상화한 구조체입니다.</p>
</li>
<li>
<p><code inline="">channel</code>은 디스크가 연결되는 컨트롤러 채널 (최대 2개)입니다.</p>
</li>
<li>
<p><code inline="">disk_sector_t</code>는 디스크의 주소 단위를 의미하며, 보통 512바이트입니다 (<code inline="">DISK_SECTOR_SIZE</code>).</p>
</li>
</ul>
<hr>
<h2>🛠 주요 함수 요약</h2>
<h3>1. <code inline="">void disk_init(void)</code></h3>
<ul>
<li>
<p><strong>용도</strong>: 디스크 시스템을 초기화합니다.</p>
</li>
<li>
<p><strong>동작</strong>:</p>
<ul>
<li>
<p>2개의 채널(<code inline="">hd0</code>, <code inline="">hd1</code>)과 각 채널당 최대 2개의 디스크(<code inline="">hd0:0</code>, <code inline="">hd0:1</code>, ...)를 설정합니다.</p>
</li>
<li>
<p>각 디스크가 실제로 존재하는지 확인하고, ATA 장치면 <code inline="">identify_ata_device()</code>로 모델명을 출력합니다.</p>
</li>
</ul>
</li>
<li>
<p><strong>사용 시점</strong>: Pintos 초기 부팅 시 자동 호출됨 (<code inline="">init.c</code>의 <code inline="">main()</code> 내부에서)</p>
</li>
</ul>
<hr>
<h3>2. <code inline="">struct disk *disk_get(int chan_no, int dev_no)</code></h3>
<ul>
<li>
<p><strong>용도</strong>: 디스크 객체를 반환합니다.</p>
</li>
<li>
<p><strong>예시</strong>:</p>
<pre><code class="language-c">struct disk *fs_disk = disk_get(0, 1); // 파일시스템 디스크
</code></pre>
</li>
</ul>
<hr>
<h3>3. <code inline="">disk_sector_t disk_size(struct disk *d)</code></h3>
<ul>
<li>
<p><strong>용도</strong>: 디스크 총 섹터 수 (용량)를 리턴합니다.</p>
</li>
<li>
<p><strong>예시</strong>:</p>
<pre><code class="language-c">printf("Disk size: %llu\n", disk_size(d));
</code></pre>
</li>
</ul>
<hr>
<h3>4. <code inline="">void disk_read(struct disk *d, disk_sector_t sec_no, void *buffer)</code></h3>
<ul>
<li>
<p><strong>용도</strong>: 디스크에서 한 섹터를 읽어 메모리 버퍼에 저장합니다.</p>
</li>
<li>
<p><strong>보장</strong>: 내부적으로 락을 잡아서 thread-safe하게 동작합니다.</p>
</li>
<li>
<p><strong>예시</strong>:</p>
<pre><code class="language-c">char buf[DISK_SECTOR_SIZE];
disk_read(d, 10, buf); // 10번 섹터 읽기
</code></pre>
</li>
</ul>
<hr>
<h3>5. <code inline="">void disk_write(struct disk *d, disk_sector_t sec_no, const void *buffer)</code></h3>
<ul>
<li>
<p><strong>용도</strong>: 메모리에서 디스크 섹터로 데이터를 씁니다.</p>
</li>
<li>
<p><strong>주의</strong>: 반드시 <code inline="">DISK_SECTOR_SIZE</code> 크기의 데이터를 넘겨야 합니다.</p>
</li>
</ul>
<hr>
<h3>6. <code inline="">void disk_print_stats(void)</code></h3>
<ul>
<li>
<p><strong>용도</strong>: 디스크 읽기/쓰기 횟수를 출력합니다.</p>
</li>
<li>
<p><strong>사용 예시</strong>:</p>
<pre><code class="language-c">disk_print_stats(); // Pintos 종료 직전 통계 출력용
</code></pre>
</li>
</ul>
<hr>
<h3>7. 내부적으로 중요한 함수</h3>
<h4><code inline="">select_sector(d, sec_no)</code></h4>
<ul>
<li>
<p>디스크 컨트롤러에게 “다음 명령은 이 섹터에 대해 작동해라”라고 지정합니다.</p>
</li>
</ul>
<h4><code inline="">issue_pio_command(c, CMD_READ_SECTOR_RETRY)</code></h4>
<ul>
<li>
<p>디스크에 실제 명령 (읽기/쓰기 등)을 내립니다.</p>
</li>
</ul>
<h4><code inline="">input_sector(c, buf)</code> / <code inline="">output_sector(c, buf)</code></h4>
<ul>
<li>
<p>읽기/쓰기 데이터를 포트로 전달합니다.</p>
</li>
</ul>
<hr>
<h2>💡 디스크 사용 예: <code inline="">inode_read_at()</code>과 연동</h2>
<pre><code class="language-c">disk_read(filesys_disk, sector_idx, buffer + offset);
</code></pre>
<ul>
<li>
<p>실제 파일 데이터를 읽는 <code inline="">inode_read_at()</code>에서 디스크에서 데이터를 읽기 위해 이 함수가 사용됩니다.</p>
</li>
</ul>
<hr>
<h2>🧪 테스트 인터럽트 지원</h2>
<p><code inline="">int 0x43</code>, <code inline="">int 0x44</code> 인터럽트를 통해:</p>
<ul>
<li>
<p><code inline="">RAX</code> ← 읽은 횟수 / 쓴 횟수 (디버깅용)</p>
</li>
</ul>
<hr>
<h2>📌 정리</h2>

함수 | 설명
-- | --
disk_init() | 디스크 컨트롤러 및 디스크 초기화
disk_get(chan, dev) | 디스크 구조체 포인터 반환
disk_size() | 디스크 용량(섹터 수) 반환
disk_read() | 섹터 단위 읽기
disk_write() | 섹터 단위 쓰기
disk_print_stats() | 읽기/쓰기 횟수 출력


<hr></body></html><!--EndFragment-->
</body>
</html>