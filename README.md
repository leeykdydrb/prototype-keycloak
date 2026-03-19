# Prototype Keycloak

Keycloak 인증 서버를 Docker로 실행하는 프로젝트입니다.

## 시작하기

### 1. Keycloak 시작

```bash
docker-compose up -d
```

### 2. Keycloak 중지

```bash
docker-compose down
```

### 3. 데이터 영속화 없이 중지 (데이터 삭제)

```bash
docker-compose down -v
```

### 4. 로그 확인

```bash
docker-compose logs -f keycloak
```

## 접속 정보

### Keycloak 관리 콘솔
- URL: http://localhost:8080/admin
- Username: `admin`
- Password: `admin`

### 기타 유용한 경로
- **관리 콘솔**: http://localhost:8080/admin
- **Master Realm**: http://localhost:8080/realms/master

## 초기 설정

### 1. 영구 관리자 계정 생성 (권장)

임시 관리자 계정 경고가 표시되면, 보안을 위해 영구 관리자 계정을 생성하세요:

1. 관리 콘솔 상단 좌측의 "Manage realms" 선택
2. 현재 선택 되어있는 realms이 "master" 인지 확인
3. 관리 콘솔 좌측에 Users 선택
4. Add user 선택
5. 사용자 정보 입력:
   - **Username**: 관리자 아이디
   - **Email**: 관리자 이메일 (선택사항)
6. "Credentials" 탭으로 이동
7. "Set password" 클릭하여 비밀번호 설정
   - **Temporary**: `Off` (영구 비밀번호)
8. "Role mapping" 탭으로 이동
9. "Assign role" 클릭
10. "Realm roles" 선택
11. "admin" 체크 후 "Assign" 클릭
12. 로그아웃 후 새로 만든 계정으로 로그인
13. (선택) 임시 관리자 계정 삭제:
    - "Users" 메뉴에서 임시 계정(`admin`) 검색
    - 계정 선택 후 "Delete" 클릭

**참고**: 개발 환경에서는 임시 계정을 그대로 사용해도 되지만, 프로덕션 환경에서는 반드시 영구 계정을 생성하세요.

### 2. Realm 생성

1. Keycloak 관리 콘솔에 로그인
2. Manage realms 에서 **Create Realm** 선택
3. Realm 이름 입력 (예: `nextcube`)
4. **Create** 클릭

**주의**: 그 이후의 작업은 Manage realms 에서 생성한 Realm 선택 하여 진행을 해야합니다.

### 3. Client 생성 및 설정

1. 왼쪽 메뉴에서 **Clients** 클릭
2. **Create client** 버튼 클릭
3. 다음 설정 입력:
   - **Client type**: `OpenID Connect`
   - **Client ID**: `nextjs-app` (또는 원하는 이름)
   - **Next**: 클릭

4. Capability config에서:
   - **Client authentication**: `On`
   - **Authorization**: `On`
   - **Authentication flow**: `Standard flow` 활성화
   - **Next**: 클릭

5. Login settings에서:
   - **Valid redirect URIs**: 
     ```
     http://localhost:3000/api/auth/callback/keycloak
     ```
   - **Valid post logout redirect URIs**
     ```
     http://localhost:3000/*
     ```
   - **Web origins**: 
     ```
     http://localhost:3000
     ```
   - **Save**: 클릭

6. Credentials 탭에서:
   - **Client secret** 값은 `prototype-next-app`의 `.env.local` 파일에 `KEYCLOAK_CLIENT_SECRET`에 설정

### 3-2. Admin API용 클라이언트 생성 (사용자 관리 등 Admin API 사용 시 필요)

Admin API를 사용하여 사용자 생성, 역할 할당 등을 하려면 Service Account가 활성화된 별도의 클라이언트가 필요합니다.

1. 왼쪽 메뉴에서 **Clients** 클릭
2. **Create client** 버튼 클릭
3. 다음 설정 입력:
   - **Client type**: `OpenID Connect`
   - **Client ID**: `nextjs-app-admin` (또는 원하는 이름)
   - **Next**: 클릭

4. Capability config에서:
   - **Client authentication**: `On` (중요!)
   - **Service accounts roles**: `On` (중요! Service Account 활성화)
   - **Next**: 클릭

5. Login settings에서:
   - **Valid redirect URIs**: (비워둬도 됨, Admin API 전용)
   - **Save**: 클릭

6. **Service accounts roles** 탭에서:
   - **Assign role** 버튼 클릭
   - **Client roles** 선택 → `realm-management` 선택
   - 필요한 역할 할당:
     - `realm-admin` (전체 관리)
     - `manage-users` (사용자 관리)
     - `manage-realm` (Realm 관리)
     - `view-users` (사용자 조회)
     - 등 필요한 권한 선택
   - **Assign** 클릭

7. Credentials 탭에서:
   - **Client secret** 값은 `prototype-next-app`의 `.env.local` 파일에 `KEYCLOAK_ADMIN_CLIENT_SECRET`에 설정
   - `.env.local`에 다음도 추가:
     ```env
     KEYCLOAK_ADMIN_CLIENT_ID=nextjs-app-admin
     ```

### 4. Realm Roles 생성

시스템에서 사용하는 역할을 Keycloak에 생성합니다:

1. 왼쪽 메뉴에서 **Realm roles** 클릭
2. **Create role** 버튼 클릭
3. 다음 역할들을 순서대로 생성:

#### ADMIN 역할 생성
- **Role name**: `ADMIN`
- **Description**: `시스템 전체 관리 권한`
- **Save**

#### MANAGER 역할 생성
- **Role name**: `MANAGER`
- **Description**: `설비 관리 권한`
- **Save**

#### USER 역할 생성
- **Role name**: `USER`
- **Description**: `기본 사용자 권한`
- **Save**

### 4-1. 시스템 구조

#### 역할 (Roles)
시스템에는 다음 3가지 역할이 정의되어 있습니다:

1. **ADMIN** (관리자)
   - 모든 권한 보유
   - 시스템 전체 관리 권한

2. **MANAGER** (매니저)
   - 설비 관리 권한
   - 보고서 생성 및 내보내기 권한

3. **USER** (사용자)
   - 기본 사용자 권한
   - 조회 권한만 보유

#### 권한 (Permissions)
시스템에는 다음 권한들이 정의되어 있습니다:

**대시보드**
- `dashboard.read` - 대시보드 조회

**설비 관리**
- `equipment.read` - 설비 조회
- `equipment.create` - 설비 생성
- `equipment.update` - 설비 수정
- `equipment.delete` - 설비 삭제

**보고서**
- `reports.read` - 보고서 조회
- `reports.create` - 보고서 생성
- `reports.export` - 보고서 내보내기

**장비 제어**
- `device.control` - 장비 제어
- `device.read` - 디바이스 조회

**설정**
- `setting.read` - 설정 조회
- `setting.update` - 설정 수정

**사용자 관리**
- `user.read` - 사용자 조회
- `user.create` - 사용자 생성
- `user.update` - 사용자 수정
- `user.delete` - 사용자 삭제

**코드 관리**
- `code.read` - 코드 조회
- `code.create` - 코드 생성
- `code.update` - 코드 수정
- `code.delete` - 코드 삭제

**권한 관리**
- `permission.read` - 권한 조회
- `permission.create` - 권한 생성
- `permission.update` - 권한 수정
- `permission.delete` - 권한 삭제

**역할 관리**
- `role.read` - 역할 조회
- `role.create` - 역할 생성
- `role.update` - 역할 수정
- `role.delete` - 역할 삭제

**메뉴 관리**
- `menu.read` - 메뉴 조회
- `menu.create` - 메뉴 생성
- `menu.update` - 메뉴 수정
- `menu.delete` - 메뉴 삭제

### 4-2. Permissions 생성

1. 왼쪽 메뉴에서 **Clients** 클릭
2. 권한을 추가할 Client ID 선택 (예: `nextjs-app`)
3. **Roles** 탭 선택
4. **Create role** 클릭
5. 정보 입력 후 **Save**
   - **Role name**: `dashboard.read`
   - **Description**: `대시보드 조회`
6. 나머지 권한들도 동일한 방법으로 생성

### 4-3. Role과 Permission 매핑

1. 왼쪽 메뉴에서 **Realm roles** 클릭
2. Permission을 매핑할 Role name 선택 (예: `ADMIN`)
3. **Associated roles** 탭 선택
4. **Assign role** 클릭
5. **Client roles** 선택
6. 매핑할 Permission들을 체크하여 **Assign** 클릭

#### 역할별 권한 매핑 요약

**ADMIN 역할**
- **Realm Role**: `ADMIN`
- **Permissions**: 모든 권한

**MANAGER 역할**
- **Realm Role**: `MANAGER`
- **Permissions**: 
  ```
  dashboard.read,
  equipment.read,
  equipment.create,
  equipment.update,
  equipment.delete,
  reports.read,
  reports.create,
  reports.export
  ```

**USER 역할**
- **Realm Role**: `USER`
- **Permissions**: 
  ```
  dashboard.read,
  equipment.read,
  reports.read
  ```

### 4-4. Permission 정보를 토큰에 포함하기 위한 설정

1. 왼쪽 메뉴에서 **Client scopes** → **Create client scope** 선택
2. 정보 입력 후 **Save**
   - **Name**: `app-permissions`
   - **Description**: `앱 권한 목록`
   - **Type**: `Default`
3. **Mappers** 탭 → **Configure a new mapper** → **User Client Role**
4. 정보 입력 후 **Save**
   - **Name**: `permissions`
   - **Client ID**: `nextjs-app`
   - **Token Claim Name**: `permissions`
   - **Claim JSON Type**: `String`
   - **Add to access token**: `On`
   - **Add to ID token**: `On`
   - **Add to userinfo**: `On`
5. 왼쪽 메뉴에서 **Clients** → Client ID 선택 (`nextjs-app`)
6. **Client scopes** 탭 선택
7. **Add client scope** 클릭
8. 생성한 Client scope인 `app-permissions` 선택 후 **Add** 클릭 → Default 선택

### 4-5. 설정 테스트

1. 왼쪽 메뉴에서 **Clients** 클릭
2. Client ID 선택 (`nextjs-app`)
3. **Client scopes** 탭 선택 → 바로 밑에 **Evaluate** 탭 선택
4. **Users** 선택 (테스트할 계정)
5. 오른쪽 하단에 **Generated access token** 선택
6. 디코딩된 token을 확인하여 **permissions** 확인

### 5. 사용자 생성 및 역할 설정

prototype-next-app의 필수 계정인 admin을 생성을 예시

1. 왼쪽 메뉴에서 "Users" 클릭
2. "Add user" 버튼 클릭
3. 사용자 정보 입력 후 저장
   - **Username**: `admin`
   - **Email**: `admin@admin.co.kr`
   - **First name**: `관`
   - **Last name**: `리자`
   - **Create**: 클릭
4. "Credentials" 탭에서 비밀번호 설정
5. "Role mapping" 탭에서 역할 할당:
   - "Assign role" 버튼 클릭
   - Realm roles 선택
   - **ADMIN** 선택
   - "Assign" 클릭
   
**중요**: 
- 사용자에게 역할을 할당하지 않으면 애플리케이션에서 권한이 없는 것으로 인식됩니다.
- 테스트를 위해 최소한 하나의 역할을 할당하세요.

## 네트워크

Keycloak 서비스는 `keycloak-network`라는 Docker 네트워크에 연결되어 있습니다.
다른 프로젝트에서 이 네트워크를 사용하려면:

```yaml
networks:
  keycloak-network:
    external: true
    name: prototype-keycloak_keycloak-network
```

## 프로덕션 환경

프로덕션 환경에서는 다음 사항을 고려하세요:

1. **데이터베이스**: H2 인메모리 DB 대신 PostgreSQL 사용
2. **HTTPS**: 역방향 프록시(Traefik, Nginx)를 통한 HTTPS 설정
3. **비밀번호**: 강력한 관리자 비밀번호 설정
4. **백업**: 정기적인 데이터베이스 백업
5. **모니터링**: 헬스체크 및 로그 모니터링

## 문제 해결

### Keycloak이 시작되지 않는 경우

1. 포트 충돌 확인: `netstat -ano | findstr :8080` (Windows)
2. 로그 확인: `docker-compose logs -f keycloak`
3. 컨테이너 재시작: `docker-compose restart keycloak`
4. 컨테이너 상태 확인: `docker-compose ps`

### 관리 콘솔에 접속할 수 없는 경우

1. 컨테이너가 완전히 시작될 때까지 대기 (약 30-60초 소요)
2. 네트워크 확인: `docker network inspect prototype-keycloak_keycloak-network`
3. 브라우저 캐시 삭제 후 재시도

### Keycloak이 느리게 시작되는 경우

Keycloak은 처음 시작 시 약 30-60초 정도 소요됩니다. 
로그에서 "Running the server in development mode" 메시지가 보이면 준비 완료입니다.

## 참고 자료

- [Keycloak 공식 문서](https://www.keycloak.org/documentation)

