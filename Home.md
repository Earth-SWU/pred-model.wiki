Welcome to the pred-model wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><p>좋은 질문이에요! 😊<br>
서버 친구가 사용하는 환경에 따라 <strong>Docker Desktop이 꼭 필요한 건 아니지만, Docker는 필수</strong>입니다.</p>
<hr>
<h3>✅ 서버가 EC2 (Ubuntu Linux 등)일 경우</h3>
<blockquote>
<p>대부분 <strong>서버 환경은 GUI가 없는 Linux</strong>이기 때문에 <strong>Docker Desktop은 설치할 수 없고</strong>, 대신 <strong>Docker CLI</strong>만 설치하면 됩니다.</p>
</blockquote>
<h4>✔ 필요한 건 이거 하나:</h4>
<pre><code class="language-bash">sudo apt install docker.io -y
</code></pre>
<ul>
<li>GUI 없는 서버에서는 <code inline="">Docker Desktop</code>이 아닌, 그냥 <code inline="">Docker 엔진</code>만 설치합니다.</li>
<li>설치 후에는 <code inline="">docker build</code>, <code inline="">docker run</code> 명령어만으로 충분히 작동합니다.</li>
</ul>
<hr>
<h3>✅ 정리하면</h3>

환경 | 필요한 것
-- | --
Windows/Mac (로컬 개발용) | Docker Desktop
Ubuntu 등 서버 | docker.io 또는 docker-ce 패키지 (CLI 기반)


<hr>
<h3>✅ 서버 친구가 해야 할 최소 작업</h3>
<pre><code class="language-bash"># 1. Docker 설치
sudo apt update
sudo apt install docker.io -y

# 2. ZIP 파일 업로드 후 압축 해제
unzip ecostep_pred.zip
cd ecostep_pred

# 3. Docker 이미지 빌드
docker build -t ecostep-api -f Dockerfile.dockerfile .

# 4. 컨테이너 실행
docker run -d -p 8000:8000 ecostep-api
</code></pre>
<hr>
<p>그래서 서버 친구는 Docker Desktop 없이도 문제없이 배포 가능하다는 점! 👍<br>
혹시 친구가 AWS EC2 세팅이나 방화벽 설정 헷갈려하면 그것도 도와줄 수 있어요.</p></body></html><!--EndFragment-->
</body>
</html>