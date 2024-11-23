## 1. 문제 상황

### 발생한 문제

- **Next.js 프로젝트에서 URL 직접 입력으로 페이지 접근 시 API 모킹 실패**
- 브라우저 콘솔에서 404 에러 발생
```
GET http://localhost:3000/api/facilities 404 (Not Found)
```

### 페이지 접근 방식별 동작 차이
**1. 정상 동작**
- Link 컴포넌트로 페이지 이동
```
<Link href="/facility/12345">테스트</Link>  // ✅ API 모킹 성공
```

**2. 오류 발생**
- 브라우저 주소창에서 직접 URL 입력
```
http://localhost:3000/facility/12345  // ❌ API 모킹 실패
```

## 2. 원인 분석
### MSW와 SSR의 초기화 타이밍 이슈
- Link로 이동: CSR에서 API 호출 → MSW 정상 동작
- URL 직접 입력: SSR에서 API 호출 → MSW 초기화 전이라 실패

```
[문제 발생 시퀀스]

Browser    Server(SSR)    MSW             API
   │           │          │               │
   │           │          │               │
   ├──────────>│          │               │  1. URL 직접 입력
   │           │          │               │
   │           ├─────────────────────────>│  2. API 데이터 요청
   │           │          │               │     ❌ MSW 초기화 안됨
   │           │          │               │
   │           │          ├──────────────>│  3. MSW 초기화 시작
   │           │          │               │     (타이밍 미스)
   │           │          │               │
```

### 주요 이슈
**1. SSR과 MSW 초기화 순서 불일치**
- SSR에서 API 호출이 MSW 초기화보다 먼저 발생
- 초기화되지 않은 MSW로 인해 API 모킹 실패

**2. Service Worker 스코프 제한**
- /public 폴더에 있는 Service Worker가 전체 도메인의 API를 모킹하지 못함
```
📁 프로젝트 구조
/public
  └── mockServiceWorker.js  // 제한된 스코프
/app
  └── facility
      └── [id]
          └── page.tsx      // API 호출
```

## 3. 해결 과정
### Step 1: MSW 초기화 시점 제어
```
// MSWComponent.tsx
export const MSWComponent = ({ children }) => {
  const [mswReady, setMswReady] = useState(false);
  
  useEffect(() => {
    const init = async () => {
      if (process.env.NODE_ENV === 'development') {
        const initMsw = await import('../mocks').then(res => res.initMsw);
        await initMsw();
        setMswReady(true);  // ✅ MSW 초기화 완료 표시
      } else {
        setMswReady(true);
      }
    };

    if (!mswReady) {
      init();
    }
  }, [mswReady]);

  // ✅ 초기화 전 렌더링 지연
  if (!mswReady && process.env.NODE_ENV === 'development') {
    return null;
  }

  return <>{children}</>;
};
```

### Step 2: Service Worker 스코프 확장
```
// next.config.js
const nextConfig = {
  async headers() {
    return [
      {
        source: '/mockServiceWorker.js',
        headers: [
          {
            key: 'Service-Worker-Allowed',
            value: '/'  // ✅ 전체 도메인으로 스코프 확장
          }
        ]
      }
    ];
  }
}
```
### Step 3: 정적 리소스 처리 최적화
```
// mocks/index.ts
export async function initMsw() {
  if (process.env.NODE_ENV === 'development') {
    if (typeof window === 'undefined') {
      const { server } = await import('./server');
      server.listen({ 
        onUnhandledRequest: 'bypass'  // ✅ 정적 리소스는 모킹하지 않고 통과
      });
    } else {
      const { worker } = await import('./browser');
      await worker.start({
        onUnhandledRequest: 'bypass',
        serviceWorker: {
          url: '/mockServiceWorker.js'
        }
      });
    }
  }
}
```

## 4. 결과 및 검증
### 테스트 케이스

**URL 직접 입력**
```
http://localhost:3000/facility/12345  // ✅ 정상 동작
```

**Link 컴포넌트 이동**
```
<Link href="/facility/12345">테스트</Link>  // ✅ 정상 동작
```

### 개선된 동작 순서
```
Browser ────────> Server(SSR)  : URL 직접 입력
                      │
                      │
MSW     ────────> MSW          : MSW 초기화
                      │
                      │         : mswReady로 대기
                      │
Server  ────────> API          : API 데이터 요청
                      │
                      │         : MSW 초기화 완료 후 요청
```

## 5. 핵심 포인트
**1) Next.js SSR과 MSW**
- SSR 환경에서는 렌더링과 API 호출 시점 관리가 중요
- mswReady 상태로 렌더링을 제어하여 안정성 확보

**2) Service Worker 이해**
- 기본적으로 자신의 위치 기준으로 제한된 스코프를 가짐
- 헤더 설정으로 전체 도메인에서 동작하도록 확장 가능

**3) MSW 설정 최적화**
- onUnhandledRequest: 'bypass'로 정적 리소스 처리 최적화
- 개발 환경(NODE_ENV === 'development')에서만 동작하도록 설정

**4) 코드 품질 향상**
- 상태 관리를 통한 안정적인 초기화 처리
- 환경별 조건부 처리로 불필요한 동작 방지

## 6. 향후 개선 사항
- MSW 초기화 시간 최적화
- 더 세밀한 에러 핸들링 추가
- 테스트 커버리지 확대