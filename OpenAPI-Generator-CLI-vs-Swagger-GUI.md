<html>
<body>
<!--StartFragment-->
<h1 data-pm-slice="1 1 []"><code><span>OpenAPI Generator CLI</span></code><span>와 </span><code><span>Swagger GUI</span></code><span>의 차이점 문서화</span></h1>

<h2><span>1. 개요</span></h2>
<p><code><span>OpenAPI Generator CLI</span></code><span>와 </span><code><span>Swagger GUI</span></code><span>는 모두 OpenAPI 스펙을 기반으로 클라이언트 코드를 생성하는 도구입니다. 두 도구는 동일한 목적을 수행하지만, 사용 방식과 코드 생성의 세부적인 차이가 존재합니다. 이 문서에서는 두 도구의 특징과 차이점을 비교합니다.</span></p>
<div><hr></div>

<h2><span>2. </span><code><span>OpenAPI Generator CLI</span></code><span> 방식</span></h2>
<h3><span>사용 방법</span></h3>
<p><code><span>OpenAPI Generator CLI</span></code><span>는 명령줄 인터페이스(CLI)를 통해 OpenAPI 스펙을 기반으로 코드를 생성합니다. 사용자는 명령어와 다양한 옵션을 통해 코드 생성을 자동화할 수 있습니다.</span></p>
<h3><span>특징</span></h3>
<ul>
  <li><span>CLI 명령어로 코드 생성</span></li>
  <li><span>자동화된 코드 생성 및 커스터마이징 옵션 제공</span></li>
  <li><span>스펙 파일 경로 및 출력 디렉토리 지정 가능</span></li>
  <li><span>여러 가지 언어 및 프레임워크 옵션 지원</span></li>
</ul>
<h3><span>사용 예시</span></h3>
<pre><code><span>openapi-generator-cli generate -i openapi.yaml -g typescript-axios -o ./src/api/generated</span></code></pre>

<h3><span>생성되는 디렉토리 구조 예시</span></h3>
<pre><code><span>src/api/generated/
├── apis/
│   ├── UserApi.ts          # 사용자 관련 엔드포인트만 정의
│   ├── PostApi.ts          # 게시물 관련 엔드포인트만 정의
│   ├── CommentApi.ts       # 댓글 관련 엔드포인트만 정의
├── models/
│   ├── UserModel.ts        # 사용자 데이터 모델 정의
│   ├── PostModel.ts        # 게시물 데이터 모델 정의
│   ├── CommentModel.ts     # 댓글 데이터 모델 정의
├── configuration.ts        # Axios 설정 관련 파일
├── index.ts                # 엔트리포인트 파일
</span></code></pre>
<p><span>위 디렉토리 구조는 OpenAPI Generator CLI를 사용하여 TypeScript로 Axios 클라이언트 코드를 생성한 예시입니다. API 관련 코드와 모델 파일들이 <code>generated</code> 폴더에 생성되며, <code>configuration.ts</code>와 <code>index.ts</code> 파일은 설정 및 초기화 작업을 처리합니다.</span></p>

<h2><span>3. </span><code><span>Swagger GUI</span></code><span> 방식</span></h2>
<h3><span>사용 방법</span></h3>
<p><code><span>Swagger GUI</span></code><span>는 웹 기반의 인터페이스를 제공하여 사용자가 OpenAPI 스펙을 직접 업로드하고, 클릭을 통해 코드를 생성할 수 있게 해줍니다. 이 도구는 주로 웹 UI에서 설정을 조정하여 코드를 생성합니다.</span></p>
<h3><span>특징</span></h3>
<ul>
  <li><span>웹 UI를 통해 코드 생성</span></li>
  <li><span>직관적이고 사용이 간편함</span></li>
  <li><span>스펙 파일을 직접 업로드하고 설정을 GUI에서 조정</span></li>
  <li><span>제공되는 프리셋을 기반으로 코드 생성을 쉽게 수행</span></li>
</ul>
<h3><span>사용 예시</span></h3>
<p><span>Swagger GUI를 통해 파일을 업로드하고 설정을 선택한 후 코드를 다운로드합니다.</span></p>

<h3><span>생성되는 디렉토리 구조 예시</span></h3>
<pre><code><span>src/api/generated/
├── api/
│   ├── ApiClient.js        # API 클라이언트 설정 파일
│   ├── ApiService.js       # API 서비스 파일
├── model/
│   ├── UserModel.js        # 사용자 데이터 모델 정의
│   ├── PostModel.js        # 게시물 데이터 모델 정의
├── configuration.js        # API 설정 관련 파일
├── index.js                # 엔트리포인트 파일
</span></code></pre>

<p><span>Swagger GUI를 사용하여 JavaScript로 생성된 코드 구조입니다. 기본적으로 <code>ApiClient.js</code>, <code>ApiService.js</code>와 같은 API 서비스 파일과 모델 파일들이 <code>generated</code> 폴더에 생성됩니다.</span></p>

<h2><span>4. 차이점 비교</span></h2>
<table border="1" cellpadding="5">
  <tr>
    <th>항목</th>
    <th><code><span>OpenAPI Generator CLI</span></code></th>
    <th><code><span>Swagger GUI</span></code></th>
  </tr>
  <tr>
    <td>사용 방식</td>
    <td><span>CLI 명령어를 사용하여 코드 생성</span></td>
    <td><span>웹 인터페이스에서 파일 업로드 및 클릭을 통해 코드 생성</span></td>
  </tr>
  <tr>
    <td>설정 방식</td>
    <td><span>CLI 옵션을 통해 세부 설정 조정</span></td>
    <td><span>GUI에서 옵션을 클릭하여 설정</span></td>
  </tr>
  <tr>
    <td>사용 편의성</td>
    <td><span>자동화 및 대규모 프로젝트에 유리</span></td>
    <td><span>초보자 친화적이고 직관적</span></td>
  </tr>
  <tr>
    <td>파일 관리</td>
    <td><span>명령어로 파일 구조 지정</span></td>
    <td><span>자동으로 생성된 기본 파일 구조 제공</span></td>
  </tr>
  <tr>
    <td>프리셋 제공</td>
    <td><span>다양한 템플릿 및 프레임워크 지원</span></td>
    <td><span>제공된 템플릿에 의존</span></td>
  </tr>
  <tr>
    <td>커스터마이징</td>
    <td><span>광범위한 커스터마이징 가능</span></td>
    <td><span>커스터마이징 기능 제한적</span></td>
  </tr>
</table>

<div><hr></div>

<h2><span>5. 결론</span></h2>
<ul>
  <li><p><span><strong>OpenAPI Generator CLI</strong><span>는 더 많은 자동화와 커스터마이징을 제공하며, 대규모 프로젝트에 적합합니다.</span></span></p></li>
  <li><p><span><strong>Swagger GUI</strong><span>는 사용자 친화적이고 직관적인 웹 기반 인터페이스를 제공하여, 빠른 테스트나 소규모 프로젝트에 유용합니다.</span></span></p></li>
  <li><p><span>두 도구 모두 OpenAPI 스펙을 바탕으로 API 클라이언트 코드를 자동 생성해 개발 생산성을 크게 향상시킬 수 있습니다.</span></p></li>
</ul>

<!--EndFragment-->
</body>
</html>
