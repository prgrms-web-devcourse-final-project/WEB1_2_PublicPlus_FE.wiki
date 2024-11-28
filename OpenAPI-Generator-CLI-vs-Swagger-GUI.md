<html>
<body>
<!--StartFragment-->
<h1>OpenAPI Generator CLI와 Swagger GUI의 차이점</h1>

<h2>1. 개요</h2>
<p>OpenAPI Generator CLI와 Swagger GUI는 모두 OpenAPI 스펙을 기반으로 클라이언트 코드를 생성하는 도구입니다. 두 도구는 동일한 목적을 수행하지만, 사용 방식과 코드 생성의 세부적인 차이가 존재합니다. 이 문서에서는 두 도구의 특징과 차이점을 비교합니다.</p>
<div><hr></div>

<h2>2. OpenAPI Generator CLI 방식</h2>
<h3>사용 방법</h3>
<p>OpenAPI Generator CLI는 명령줄 인터페이스(CLI)를 통해 OpenAPI 스펙을 기반으로 코드를 생성합니다. 사용자는 명령어와 다양한 옵션을 통해 코드 생성을 자동화할 수 있습니다.</p>

<h3>특징</h3>
<ul>
  <li>CLI 명령어로 코드 생성</li>
  <li>자동화된 코드 생성 및 커스터마이징 옵션 제공</li>
  <li>스펙 파일 경로 및 출력 디렉토리 지정 가능</li>
  <li>여러 가지 언어 및 프레임워크 옵션 지원</li>
</ul>

<h3>사용 예시</h3>
<p>다음 명령어는 OpenAPI Generator CLI를 사용하여 TypeScript로 Axios 클라이언트 코드를 생성하는 예시입니다:</p>
<pre><code>openapi-generator-cli generate -i openapi.yaml -g typescript-axios -o ./src/api/generated</code></pre>

<h3>생성되는 디렉토리 구조 예시</h3>
<pre><code>src/api/generated/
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
</code></pre>
<p>위 디렉토리 구조는 OpenAPI Generator CLI를 사용하여 TypeScript로 Axios 클라이언트 코드를 생성한 예시입니다. API 관련 코드와 모델 파일들이 <code>generated</code> 폴더에 생성되며, <code>configuration.ts</code>와 <code>index.ts</code> 파일은 설정 및 초기화 작업을 처리합니다.</p>

<h2>3. Swagger GUI 방식</h2>
<h3>사용 방법</h3>
<p>Swagger GUI는 웹 기반의 인터페이스를 제공하여 사용자가 OpenAPI 스펙을 직접 업로드하고, 클릭을 통해 코드를 생성할 수 있게 해줍니다. 이 도구는 주로 웹 UI에서 설정을 조정하여 코드를 생성합니다.</p>

<h3>특징</h3>
<ul>
  <li>웹 UI를 통해 코드 생성</li>
  <li>직관적이고 사용이 간편함</li>
  <li>스펙 파일을 직접 업로드하고 설정을 GUI에서 조정</li>
  <li>제공되는 프리셋을 기반으로 코드 생성을 쉽게 수행</li>
</ul>

<h3>사용 예시</h3>
<p>Swagger GUI를 통해 파일을 업로드하고 설정을 선택한 후 코드를 다운로드합니다.</p>

<h3>생성되는 디렉토리 구조 예시</h3>
<pre><code>src/api/generated/
├── api/
│   ├── ApiClient.js        # API 클라이언트 설정 파일
│   ├── ApiService.js       # API 서비스 파일
├── model/
│   ├── UserModel.js        # 사용자 데이터 모델 정의
│   ├── PostModel.js        # 게시물 데이터 모델 정의
├── configuration.js        # API 설정 관련 파일
├── index.js                # 엔트리포인트 파일
</code></pre>
<p>Swagger GUI를 사용하여 JavaScript로 생성된 코드 구조입니다. 기본적으로 <code>ApiClient.js</code>, <code>ApiService.js</code>와 같은 API 서비스 파일과 모델 파일들이 <code>generated</code> 폴더에 생성됩니다.</p>

<h2>4. 차이점 비교</h2>
<table style="width:100%; border-collapse: collapse; text-align: left;">
  <tr>
    <th style="background-color: #f2f2f2; padding: 8px;">항목</th>
    <th style="background-color: #f2f2f2; padding: 8px;">OpenAPI Generator CLI</th>
    <th style="background-color: #f2f2f2; padding: 8px;">Swagger GUI</th>
  </tr>
  <tr>
    <td style="padding: 8px;">사용 방식</td>
    <td style="padding: 8px;">CLI 명령어를 사용하여 코드 생성</td>
    <td style="padding: 8px;">웹 인터페이스에서 파일 업로드 및 클릭을 통해 코드 생성</td>
  </tr>
  <tr>
    <td style="padding: 8px;">설정 방식</td>
    <td style="padding: 8px;">CLI 옵션을 통해 세부 설정 조정</td>
    <td style="padding: 8px;">GUI에서 옵션을 클릭하여 설정</td>
  </tr>
  <tr>
    <td style="padding: 8px;">사용 편의성</td>
    <td style="padding: 8px;">자동화 및 대규모 프로젝트에 유리</td>
    <td style="padding: 8px;">초보자 친화적이고 직관적</td>
  </tr>
  <tr>
    <td style="padding: 8px;">파일 관리</td>
    <td style="padding: 8px;">명령어로 파일 구조 지정</td>
    <td style="padding: 8px;">자동으로 생성된 기본 파일 구조 제공</td>
  </tr>
  <tr>
    <td style="padding: 8px;">프리셋 제공</td>
    <td style="padding: 8px;">다양한 템플릿 및 프레임워크 지원</td>
    <td style="padding: 8px;">제공된 템플릿에 의존</td>
  </tr>
  <tr>
    <td style="padding: 8px;">커스터마이징</td>
    <td style="padding: 8px;">광범위한 커스터마이징 가능</td>
    <td style="padding: 8px;">커스터마이징 기능 제한적</td>
  </tr>
</table>

<div><hr></div>

<h2>5. 결론</h2>
<ul>
  <li><p><strong>OpenAPI Generator CLI</strong>는 더 많은 자동화와 커스터마이징을 제공하며, 대규모 프로젝트에 적합합니다.</p></li>
  <li><p><strong>Swagger GUI</strong>는 사용자 친화적이고 직관적인 웹 기반 인터페이스를 제공하여, 빠른 테스트나 소규모 프로젝트에 유용합니다.</p></li>
  <li><p>두 도구 모두 동일한 목표를 가지고 있지만, 각기 다른 사용 환경에 적합하여 선택할 수 있습니다.</p></li>
  <li><p>두 도구 모두 OpenAPI 스펙을 바탕으로 API 클라이언트 코드를 자동 생성해 개발 생산성을 크게 향상시킬 수 있습니다.</p></li>
</ul>

<!--EndFragment-->
</body>
</html>
