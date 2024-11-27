# API 스펙 동기화 가이드

## 1. OpenAPI Generator 설정

### 1.1. 설치

```bash
# OpenAPI Generator CLI 설치
pnpm add -D @openapitools/openapi-generator-cli
```
### 1.2. 스크립트 설정
```
// package.json
{
  "scripts": {
    "generate-api": "openapi-generator-cli generate -i swagger.json -g typescript-axios -o src/api/generated --skip-validate-spec"
  }
}
```
- [OpenAPI Generator 실행을 위한 Java 설치 및 환경 변수 설정](https://github.com/prgrms-web-devcourse-final-project/WEB1_2_PublicPlus_FE/wiki/Java-%EC%84%A4%EC%B9%98-%EB%B0%8F-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EC%84%A4%EC%A0%95-%EA%B3%BC%EC%A0%95)

## 2. API 클라이언트 설정
```typescript
// shared/api/client.ts
import { Configuration, FacilityControllerApi } from '@/api/generated';

const config = new Configuration({
  basePath: '' // Swagger 문서의 경로와 일치하도록 빈 문자열
});

export const api = {
  facility: new FacilityControllerApi(config)
};
```

## 3. 서비스 레이어 구현
```typescript
// entities/facility/api/facilityService.ts
import { api } from '@/shared/api/client';
import type { 
  FacilityDetailsResponseDTO, 
  FacilityFilterDTO 
} from '@/api/generated';

export const facilityService = {
  // 생성된 Response DTO 타입 활용
  getFacilityDetail: async (id: string): Promise<FacilityDetailsResponseDTO> => {
    try {
      // 생성된 API 메서드 사용
      const { data } = await api.facility.readFacilityDetails(id);
      return data;
    } catch (error) {
      // 에러 처리
    }
  },

  // 다른 API 메서드들...
};
```
## 4. Query Hook 구현
```typescript
// features/facility/model/queries.ts
import { useQuery } from '@tanstack/react-query';
import { facilityService } from '../api/facilityService';
import type { FacilityFilterDTO } from '@/api/generated';

export const useFacilityDetail = (id: string) => {
  return useQuery({
    queryKey: ['facility', id],
    queryFn: () => facilityService.getFacilityDetail(id),
    enabled: !!id
  });
};

// 다른 Query Hook들...
```
## 5. MSW 핸들러 구현
```typescript
// mocks/handlers/facility.ts
import { HttpResponse, http } from 'msw';
import type { FacilityDetailsResponseDTO } from '@/api/generated';

export const facilityHandlers = [
  // Swagger 문서의 경로와 동일하게 설정
  http.get<{ facilityId: string }>(
    '/api/facility-detail/:facilityId',
    ({ params }) => {
      // 생성된 DTO 타입과 동일한 형태로 응답
      const mockData: FacilityDetailsResponseDTO = {
        facilityId: params.facilityId,
        // ... 나머지 필드
      };

      return HttpResponse.json(mockData);
    }
  ),

  // 다른 핸들러들...
];
```
### API 스펙 변경 시 작업 순서
1. 새로운 Swagger 문서를 받기
2. pnpm generate-api 실행하여 타입과 API 클라이언트 재생성
3. 생성된 코드에 맞춰 서비스 레이어 수정
4. Query Hook 업데이트
5. MSW 핸들러 수정

### 주의사항
- 타입 단언(as) 사용 지양
- API 응답 구조 확인
- 에러 처리 일관성 유지
- MSW 모의 데이터는 실제 API 응답과 동일한 구조 유지

### 장점
- 타입 안정성 보장
- API 스펙과 프론트엔드 코드 동기화
- 개발 생산성 향상
- 에러 사전 방지
- 테스트 용이성

**이렇게 구성하면 API 스펙 변경 시 빠르게 대응할 수 있고, 타입 안정성도 보장됩니다.**


