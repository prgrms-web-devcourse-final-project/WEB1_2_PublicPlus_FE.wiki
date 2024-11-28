<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><code><span>generate-api</span></code><span>와 </span><code><span>generate-client</span></code><span>의 차이점 문서화</span></h1><h2><span>1. 개요</span></h2><p><code><span>generate-api</span></code><span>와 </span><code><span>generate-client</span></code><span>는 OpenAPI 스펙을 기반으로 TypeScript 코드와 Axios 클라이언트를 생성하는 방식입니다. 두 방식의 차이는 주로 파일 구조와 코드의 세분화 수준에서 나타납니다. 이 문서에서는 두 방식의 특징과 차이점을 구체적인 예시와 함께 설명합니다.</span></p><div><hr></div><h2><span>2. </span><code><span>generate-api</span></code><span> 방식</span></h2><h3><span>파일 구조</span></h3><pre><code><span>src/api/generated/
├── api.ts               # API 요청 함수가 모두 포함된 파일
├── configuration.ts     # Axios 설정 관련 파일
├── index.ts             # 엔트리포인트 파일
├── models.ts            # 모든 데이터 모델 정의 파일</span></code></pre><h3><span>특징</span></h3><ul data-spread="false"><li><p><span>API 요청 함수가 하나의 파일(</span><code><span>api.ts</span></code><span>)에 통합되어 관리됩니다.</span></p></li><li><p><span>데이터 모델도 하나의 파일(</span><code><span>models.ts</span></code><span>)에서 관리됩니다.</span></p></li><li><p><span>구조가 단순하지만, 엔드포인트나 모델이 많아질수록 파일 크기가 커질 수 있습니다.</span></p></li></ul><h3><span>코드 예시</span></h3><p><span><strong>api.ts</strong></span><span> (모든 엔드포인트 포함):</span></p><pre><code><span>export const getUser = async (userId: string) =&gt; {
  return axios.get(`/users/${userId}`);
};

export const getPosts = async () =&gt; {
  return axios.get(`/posts`);
};</span></code></pre><p><span><strong>models.ts</strong></span><span> (모든 모델 포함):</span></p><pre><code><span>export interface User {
  id: string;
  name: string;
}

export interface Post {
  id: string;
  title: string;
  content: string;
}</span></code></pre><div><hr></div><h2><span>3. </span><code><span>generate-client</span></code><span> 방식</span></h2><h3><span>파일 구조</span></h3><pre><code><span>src/api/generated/
├── apis/
│   ├── UserApi.ts          # 사용자 관련 엔드포인트만 정의
│   ├── PostApi.ts          # 게시물 관련 엔드포인트만 정의
│   ├── CommentApi.ts       # 댓글 관련 엔드포인트만 정의
├── models/
│   ├── UserModel.ts        # 사용자 데이터 모델 정의
│   ├── PostModel.ts        # 게시물 데이터 모델 정의
│   ├── CommentModel.ts     # 댓글 데이터 모델 정의
├── configuration.ts        # Axios 설정 관련 파일
├── index.ts                # 엔트리포인트 파일</span></code></pre><h3><span>특징</span></h3><ul data-spread="false"><li><p><span><strong>엔드포인트별로 파일이 나뉨</strong></span><span>: </span><code><span>UserApi</span></code><span>, </span><code><span>PostApi</span></code><span>처럼 API별로 구체적인 파일이 생성됩니다.</span></p></li><li><p><span><strong>모델도 파일별로 분리</strong></span><span>: </span><code><span>UserModel</span></code><span>, </span><code><span>PostModel</span></code><span>처럼 각각의 데이터 모델 정의가 개별 파일로 분리됩니다.</span></p></li><li><p><span>더 세분화된 구조로, 필요한 파일만 선택적으로 import 가능합니다.</span></p></li></ul><h3><span>코드 예시</span></h3><p><span><strong>UserApi.ts</strong></span><span> (사용자 엔드포인트):</span></p><pre><code><span>export const getUser = async (userId: string) =&gt; {
  return axios.get(`/users/${userId}`);
};</span></code></pre><p><span><strong>PostApi.ts</strong></span><span> (게시물 엔드포인트):</span></p><pre><code><span>export const getPosts = async () =&gt; {
  return axios.get(`/posts`);
};</span></code></pre><p><span><strong>UserModel.ts</strong></span><span> (사용자 모델):</span></p><pre><code><span>export interface User {
  id: string;
  name: string;
}</span></code></pre><p><span><strong>PostModel.ts</strong></span><span> (게시물 모델):</span></p><pre><code><span>export interface Post {
  id: string;
  title: string;
  content: string;
}</span></code></pre><div><hr></div><h2><span>4. 차이점 비교</span></h2>
항목 | generate-api | generate-client
-- | -- | --
파일 구조 | 단일 파일로 통합 관리 | 기능별로 세분화된 파일 생성
API 요청 함수 | 한 파일에 모든 엔드포인트 포함 | 엔드포인트별 파일로 분리
모델 관리 | 모든 모델이 한 파일에 포함 | 모델별 파일로 분리
사용성 | 단순하고 초기 설정이 빠름 | 유지보수에 유리, 필요한 파일만 import 가능
적용 상황 | 간단한 프로젝트에 적합 | API가 많고 복잡한 프로젝트에 적합

<div><hr></div><h2><span>5. 결론</span></h2><ul data-spread="true"><li><p><span><strong>프로젝트 규모</strong></span><span>와 </span><span><strong>요구사항</strong></span><span>에 따라 적합한 방식을 선택하면 됩니다.</span></p><ul data-spread="false"><li><p><span>간단한 프로젝트에서는 </span><code><span>generate-api</span></code><span> 방식이 효율적입니다.</span></p></li><li><p><span>API 엔드포인트가 많고 유지보수가 필요한 대규모 프로젝트에서는 </span><code><span>generate-client</span></code><span> 방식이 더 적합합니다.</span></p></li></ul></li><li><p><span>두 방식 모두 OpenAPI 스펙을 활용해 API 요청 로직을 자동 생성해 주므로 개발 생산성을 높이는 데 기여할 수 있습니다.</span></p></li></ul><p></p><!--EndFragment-->
</body>
</html>