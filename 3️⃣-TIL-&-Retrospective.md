# 1. TIL
## 🔸 NestJS
### ✨ 요청으로 들어오는 값을 `DTO` 클래스로 형변환 시키는 방법
- `REST API`를 만들 때 보통 `JSON` 포맷을 사용하여 데이터를 전송한다. 이때 요청으로 들어오는 `JSON`은 자바스크립트 리터럴 객체이지, 클래스의 인스턴스가 아니다.
- 이 값을 가공하거나 추가하는 등의 비즈니스 로직이 수반되는데, 리터럴 객체인 경우 받은 값을 가공하는 로직을 별도의 함수에서 처리해야 한다.
- 하지만 리터럴 객체를 클래스로 변환한다면 값을 가공하는 로직을 클래스 내부의 함수로 만들 수 있으므로 상태와 행위가 한 곳에 있는 응집력 높은 코드를 작성할 수 있다.
  - 참고 자료
    - [TypeScript 환경에서 class-transformer 적극적으로 사용하기](https://jojoldu.tistory.com/617)
- `NestJS`에서 제공하는 `Validation Pipe`를 활용하면 요청으로 들어오는 값(`Body`, `Query Parameter`, `Path Variable`)의 검증을 거쳐서 형변환까지 시킬 수 있다.
- `Global Validation Pipe`를 사용할 때 아래와 같이 `{ transform: true }` 옵션을 설정해주면, 컨트롤러 함수 파라미터에 지정한 타입의 클래스로 형변환된다.
```ts
// app.module.ts

providers: [
  {
    provide: APP_PIPE,
    useFactory: () =>
      new ValidationPipe({
        transform: true, // DTO 클래스로 자동 형변환
        whitelist: true, //DTO 클래스에 없는 속성 제거
      }),
  },
],
```

<br>

## 🔸 TypeORM
### ✨ 엔티티 id의 타입이 uuid일 때 자동 생성하기
```ts
import { v4 as uuid } from 'uuid';

@PrimaryGeneratedColumn('uuid')
id: string;
```
- TypeORM 데코레이터를 통해 위와 같이 설정해주면 `{ synchronize: true }` 옵션 설정 후 테이블 생성 시 아래와 같은 `PostgreSQL` 쿼리가 실행된다.
```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
ALTER TABLE "users" ALTER COLUMN "id" SET DEFAULT uuid_generate_v4();
```
- `PostgreSQL`의 `Extension`은 확장 플러그인과 같은 개념이다. 
- `Extension` 목록 중 `uuid-ossp`에 `uuid_generate_v4()` 함수가 포함되어 있고, 해당 함수를 사용하기 위해서 `uuid_ossp` 활성화 해주는 쿼리가 `CREATE EXTENSION`이다.
- 참고 자료
  - [postgres uuid를 id column으로 사용하기](https://velog.io/@song22861/postgres-uuid%EB%A5%BC-id-column%EC%9C%BC%EB%A1%9C-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)

<br>

### ✨ TypeORM upsert()의 한계
- 다중 컬럼 유니크 제약 조건이 걸린 컬럼들에 대한 ON CONFLICT 구문이 동작하지 않는다.
- `upsert()`를 실행하면 `insert into users values() on conflict(col1, col2, ...) do update ...`가 실행된다.
- 각 컬럼에 unique 제약 조건이 걸린 경우이거나, PK 기준으로만 되는 듯 하다.
- PostgreSQL 쿼리 중에 on conflict on contraints

## 🔸 PostgreSQL



## 🔸 JavaScript
### ✨ `Number()`와 `parseInt()`의 차이
- 파라미터로 `null`을 넘겨줄 때
```js
Number(null);  // 0
parseInt(null); // NaN
```
- 파라미터로 `undefined`를 넘겨줄 때
```js
Number(undefined); // NaN
parseInt(undefined); // NaN
```
- 파라미터로 `null` 또는 `string`을 넘겨주는 상황일 경우 `parseInt()` 보다는 `NaN`에 대한 예외 처리가 필요 없으므로 `Number()`를 쓰면 코드가 좀 더 간결해질 것 같다. 

<br>

## 🔸 Docker
### ✨ 빌드 스테이지와 실행 스테이지 나누기
- 빌드 이미지와 실행 이미지를 나누는 것을 `Multi Stage Build`라고 한다.
- 여러 스테이지에서 빌드하고 최종적으로 실행에 필요한 최소한의 파일만 포함시키기 위함이다.
- 빌드 스테이지에서는 빌드에 필요한 도구와 의존성을 포함하고, 실행 스테이지에서는 최소한의 파일만 갖는 이미지를 실행하여 깔끔하게 컨테이너를 관리할 수 있다.
- `FROM`을 기준으로 작업 공간이 분리된다.
- 빌드 후에 빌드 스테이지의 `WORKDIR`은 자동으로 삭제된다.
- 참고 자료
  - [Dockerfile Multi Stage](https://malwareanalysis.tistory.com/417)
  - [Docker multi-stage build를 통해 이미지 경량화하기](https://www.hahwul.com/2020/10/07/docker-multistage-build-for-optimazation/)
  - [CI(Continous Integration) 환경을 위한 npm ci command](https://trustyoo86.github.io/npm/2018/03/28/npm-ci-command.html)
- **`Multi Stage`로 작성한 `Dockerfile`**
```dockerfile
# --빌드 스테이지--
# 기반이 되는 이미지 레이어
FROM node:18 AS builder
# 작업 디렉토리 설정
WORKDIR /usr/app/source
# 앱의 소스 코드 복사
COPY . .
# 의존성 설치(package-lock.json 기준 & dev-Dependencies 포함)
RUN npm ci
# 빌드
RUN npm run build

# --실행 스테이지--
# 기반이 되는 이미지 레이어
FROM node:18
# 작업 디렉토리 설정
WORKDIR /usr/app/build
# 빌드한 소스 코드 복사(실행에 필요한 것만)
COPY --from=builder /usr/app/source/package*.json .
COPY --from=builder /usr/app/source/dist ./dist
COPY --from=builder /usr/app/source/.production.env .
# 의존성 설치(dev-Dependencies 제외)
RUN npm ci --only=production
# 노출할 포트 지정
EXPOSE 5190
# 앱 실행
CMD ["npm", "run", "start"]
```

<br>

### ✨ `.dockerIgnore` 작성하기
- `src`, `package.json`, `package-lock.json`, `.env`, `tsconfig.json`, `tsconfig.build.json` 을 제외하고 모두 .dockerignore에 넣어줘야 된다. 나머지는 프로덕션 앱 실행에는 필요없는 파일들이다.
- 참고 자료
  - [참고 깃허브](https://github.com/Saluki/nestjs-template/blob/master/.dockerignore)
- 실제 작성한 `.dockerignore` 파일
```
# Versioning and metadata
.git
.gitignore
.dockerignore

# 빌드 결과물들
dist
node_modules
coverage

# 프로덕션과 관련없는 환경변수 파일
.development.env
.template.env
.test.env

# 프로덕션과 관련없는 파일들
.github
.idea
database
test
.eslintrc.js
.prettierrc
docker-compose.db.yml
Dockerfile
init.sql
nest-cli.json
README.md
```

<br>

### ✨ 빌드 & 실행
```bash
docker build [빌드 옵션] -t [이미지 이름] [Dockerfile 경로]
```
- 빌드 옵션
  - `--platform linux/amd64` : `AMD64` 아키텍처로 빌드
    - 빌드 환경이 `ARM`이고(e.g. `M1 Mac`), 이미지를 실행하는 `AWS EC2` 인스턴스 환경이 `x86`이면 서로 호환되지 않아 `Docker` 이미지가 실행되지 않는다.
    - `AWS` 프리티어 기준으로 `x86`만 무료로 쓸 수 있고, `ARM`은 과금된다.
    - `Docker` 이미지를 두 `CPU` 아키텍처에서 호환되도록 빌드하려면 `AMD 64`로 지정하면 된다.
    - 다중 플랫폼 지원을 위해 한 번에 여러 플랫폼으로 빌드하려면 `buildx`를 활용할 수도 있다. [[참고]](https://80000coding.oopy.io/54dc871d-30c9-46cb-b609-2e8831541b5e)
  - 참고 자료
    - [[Docker] 이미지 플랫폼 관련 에러(The requested image's platform (linux/arm64/v8) does not match the detected host platform (linux/amd64) ...)](https://sas-study.tistory.com/425)
    - [이제는 개발자도 CPU 아키텍처를 구분해야 합니다.](https://velog.io/@480/%EC%9D%B4%EC%A0%9C%EB%8A%94-%EA%B0%9C%EB%B0%9C%EC%9E%90%EB%8F%84-CPU-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EB%A5%BC-%EA%B5%AC%EB%B6%84%ED%95%B4%EC%95%BC-%ED%95%A9%EB%8B%88%EB%8B%A4)

<br>

```bash
docker run [실행 옵션] [이미지이름]
```
- 실행 옵션
  - `--name` : 컨테이너 이름 지정
  - `-p` : 포트 바인딩
    - 호스트 머신 포트 : 컨테이너 포트
    - `Dockerfile`의 `EXPOSE`로 지정해준 포트를 바인딩하면 된다.
  - `-d` : 백그라운드 실행
- 참고 자료
  - [[Docker] 도커 파일의 EXPOSE와 "docker run -p" 명령의 차이점](https://hbase.tistory.com/98)

<br>

### ✨ 생각해봐야 할 것
- 프로덕션 환경에서 환경 변수 파일`.env`이 컨테이너 안에 들어있는게 보안상 괜찮을까?
  - `GPT` 피셜로는 테스트나 로컬 개발 환경이 아니라면 `.env` 파일 말고 다르게 관리하는 게 좋다고 한다.
- `GPT` 피셜 대안
  1. `Docker Compose`의 `env_file` 옵션을 사용하여 `.env` 파일을 컨테이너에 전달한다.
  2. `EC2` 인스턴스의 환경 변수 또는 `Docker Compose` 파일의 `environment` 섹션을 사용하여 환경 변수를 직접 설정한다.
  3. `Kubernetes` 또는 `Docker Swarm`과 같은 오케스트레이션 도구를 사용하는 경우 `ConfigMap` 또는 `Secrets`를 활용한다.

<br>

### ✨ Docker Hub에 이미지 올리기
1. Docker Hub 홈페이지에서 로그인 후, create repository 를 통해 이미지를 업로드할 repoistory를 만든다.
2. 터미널에서 해당 Docker Hub 계정에 로그인 한다.
```bash
# 아래 방법 중 하나로 로그인(로컬에 인증정보 저장됨)
# 1. 액세스 토큰으로 로그인
docker login -u {accessToken}
# 2. 비밀번호로 로그인
docker login
> username: 
> password: 

# 로그아웃(로컬에 저장된 인증 정보 삭제됨)
docker logout 
```
3. 이미지 업로드
```bash
docker push [도커허브 유저네임]/[도커허브 레파지토리 이름]:태그
```
- 빌드 할 때 이미지 이름을 `[도커허브 유저네임]/[도커허브 레파지토리 이름]:태그`로 지정해주는 게 편하다.

<br>

### ✨ Docker로 앱 빌드 후 다른 컨테이너 접근 안 될 때(로컬 개발 환경)
```bash
Error: connect ECONNREFUSED 127.0.0.1:5432
```
- 로컬 개발 환경에서 데이터베이스를 `docker-container`로 실행 중이고, Docker로 앱 빌드 후 실행 시 데이터베이스 커넥션 연결이 안 될 때 위와 같은 에러가 발생한다.
- 원인
  - Docker는 실행 환경을 격리시키기 때문에 앱이 실행 중인 컨테이너의 호스트, 데이터베이스가 실행 중인 컨테이너의 호스트가 다르다.
  - 앱 빌드할 때 데이터베이스의 호스트를 `localhost`로 지정했다면 앱 실행 환경의 로컬 호스트에는 데이터베이스가 실행되지 않으므로 커넥션 에러가 발생한다.
- 해결 방법
  - `localhost`가 아니라 `host.docker.internal`로 지정해준다.
  - 이렇게 하면 컨테이너에서 호스트 머신의 `localhost`에 접근할 수 있다.
  - `Docker Compose`를 사용하면 따로 설정해주지 않아도 컨테이너끼리 연결되지만, 프로덕션에서는 데이터베이스를 같은 네트워크에 두지 않기 때문에 테스트 할 때만 이용해 볼 수 있을 것 같다.
- 참고 자료
  - [sequlize에서 docker postgresql 연결오류(HostNotFoundError [SequelizeHostNotFoundError]: getaddrinfo ENOTFOUND docker-db)](https://jonyo.tistory.com/153)
  - [[Docker] Docker 컨테이너에서 호스트 머신의 로컬호스트에 접속하는 방법(host.docker.internal)](https://kimjingo.tistory.com/239)

<br>

# 2. Retrospective(with 4L)


## 2023.11.25
- `Liked` 좋았던 것

- `Learned` 배운 것

- `Lacked` 부족했던 것

- `Longed for` 바라는 것