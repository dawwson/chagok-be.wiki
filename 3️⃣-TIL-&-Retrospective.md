# 1. TIL
## 1-1. NestJS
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

### ✨ `jest did not exit one second after the test run has completed.` 에러 해결 방법
- 데이터베이스 커넥션이 남아있거나 앱이 종료되지 않아서 발생하는 문제로 예상된다.
- `afterAll()` 또는 `afterEach()`에서 app.close()를 해줘야 한다.(앱을 종료하면 데이터베이스 커넥션도 종료된다.)

<br>

### ✨ 중첩 객체를 `DTO` 클래스로 검증하기
- 요청으로 넘어오는 리터럴 객체를 `NestJS`의 `Validation Pipe`로 검증할 때, 중첩 객체 또는 중첩 객체 배열을 검증할 수 있다.
- `class-validator`에서 제공하는 `@ValidateNested()`와 `class-transformer`에서 제공하는 `@Type()`을 활용한다.
```ts
import { IsArray, IsNumber, IsPositive, ValidateNested } from 'class-validator';
import { Type } from 'class-transformer';

export class BudgetByCategory {
  @IsNumber()
  categoryId: number;

  @IsNumber()
  @IsPositive()
  amount: number;
}

export class SetMonthlyBudgetRequestBody {
  // 배열인지 검증
  @IsArray()
  // 중첩 객체 또는 배열 검증(each: true -> 배열의 각 요소 모두 검증)
  @ValidateNested({ each: true })
  // 지정한 클래스 타입으로 변환(validation pipe - transform: true 옵션만으로 형변환 안 됨)
  @Type(() => BudgetByCategory)
  budgetsByCategory: BudgetByCategory[];
}
```

<br>

### ✨ `in-memory` 데이터베이스로 테스트 코드 작성하기(with `pg-mem`)
- 문제 상황
  - `E2E` 테스트를 하면서 실제 데이터베이스와 연결하여 진행하였는데, 테스트 종료 후에 새롭게 저장되고 변경된 데이터를 초기화 시켜주는 작업을 해줘야 했다.
  - 하지만 테스트 끝나고 다시 개발해야 되는데, 기껏 만들어 놓은 다양한 데이터들이 테스트 종료 후에 모두 사라져서 새롭게 `seeding` 해줘야 하는 것이 불편했다.
  - 이 문제는 다른 별도의 데이터베이스를 만들면 해결되긴 한다. 다른 문제가 하나 더 있다면 **테스트 속도**이다. 매 테스트 케이스마다 데이터를 날리고, 다시 주입하고, ... 테스트 케이스가 늘어날수록 테스트 시간이 늘어난다.
  - 데이터베이스를 연결하지 않고 모킹을 사용해서 테스트를 해보는 방안도 고민해보았으나, 테스트할 때 **모킹을 남용하면 안 된다**는 글을 접하게 됐다. 결국 테스트만 통과하는 코드가 될 수 있기 때문이다. [[참고1]](https://medium.com/@chanhyeonglee/mock-%EA%B0%9D%EC%B2%B4-%EB%82%A8%EC%9A%A9%EC%9D%80-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C%EB%A5%BC-%EB%A7%9D%EC%B9%9C%EB%8B%A4-f38129e5d40a) [[참고2]](https://blog.outsider.ne.kr/1275)
  - 실제 데이터베이스에 접근하지 않으면서, 데이터베이스 모킹을 사용하지 않고, 데이터베이스에 실제로 데이터가 `CRUD` 되는지 확인할 수 있는 방법이 어떤 게 있을지 고민해보았다.
  - 예전에 들었던 스프링 강의를 통해 `h2` 데이터베이스를 `in-memory` 모드로 실행하여 테스트를 진행해봤던 경험이 떠올랐다. `PostgreSQL`에서는 내부적으로 지원해주진 않는 것 같았고 `pg-mem`이라는 라이브러리가 거의 유일해보였다. 마침 `NPM` 주간 다운로드수가 10만 이상으로 아주 낮지 않았고, 버전 업데이트도 꾸준히 되고 있다고 보여 좋은 선택지라는 생각이 들었다.(2023.11.26 기준)

    <img width="373" alt="image" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/9474a1be-1b75-4d0c-a052-5f8d3fb55ac0">

- `pg-mem`이란?
  - `PostgreSQL`을 모방하여 메모리에서 실행시킬 수 있는 애뮬레이션 라이브러리이다.
  - [[NPM 링크]](https://www.npmjs.com/package/pg-mem)
- 적용 방법
  1. `E2E` 테스트에 사용할 최상위 모듈을 설정한다.(`AppModule`과 `imports`하는 요소들이 다르다.)
  ```ts
  @Module({
    imports: [
      ConfigModule.forRoot({
        envFilePath: ['.test.env'],
        load: [dbConfig, serverConfig],
        isGlobal: true,
      }),
      // NOTE: TypeORM DataSource를 프로바이더로 등록됩니다. 세부 옵션은 initialize-data-source.ts에서 설정합니다.
      TypeOrmModule.forRoot(),
      AuthModule,
      CategoryModule,
      BudgetModule,
      ExpenseModule,
    ],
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
  })
  export class InMemoryTestingModule {}
  ```

  2. 데이터베이스에 대한 설정을 해준다. `TypeOrmModule`의 `{ synchronize: true }` 옵션을 통해 테이블이 생성될 때 수행되는 쿼리를 정의한다.
  ```ts
  import { newDb, IMemoryDb, DataType } from 'pg-mem';
  import { v4 } from 'uuid';

  export const setupMemoryDb = (): IMemoryDb => {
    const db = newDb({
      autoCreateForeignKeyIndices: true,
    });

    db.public.registerFunction({
      // SELECT * FROM version();
      name: 'version',
      // 쿼리 결과
      implementation: () =>
        'PostgreSQL 16.0 (Debian 16.0-1.pgdg120+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 12.2.0-14) 12.2.0, 64-bit',
    });

    db.public.registerFunction({
      // SELECT * FROM current_database();
      name: 'current_database',
      // 쿼리 결과
      implementation: () => 'test',
    });

    // CREATE EXTENSION IF NOT EXISTS "uuid-ossp"
    db.registerExtension('uuid-ossp', (schema) => {
      schema.registerFunction({
        name: 'uuid_generate_v4',
        returns: DataType.uuid,
        implementation: v4,
        impure: true,
      });
    });

    return db;
  };
  ```

  3. `InMemoryTestingModule`에서 `imports`를 통해 프로바이더로 등록된 `DataSource`에 대한 설정을 해준다. 
    - 이때 `Host`, `Port`, `Username`, `Password`, `Database` 이름은 필요하지 않다.👍 
    - 다만 나머지는 `AppModule`에서와 동일하게 설정해줘야 한다. 
    - 마찬가지로 `{ synchronize: true }` 옵션을 설정하면 엔티티를 기반으로 데이터베이스가 생성된다.
  ```ts
  import { IMemoryDb } from 'pg-mem';
  import { DataSource } from 'typeorm';
  import SnakeNamingStrategy from 'typeorm-naming-strategy';

  export const initializeDataSource = async (
    db: IMemoryDb,
  ): Promise<DataSource> => {
    const dataSource: DataSource = await db.adapters.createTypeormDataSource({
      type: 'postgres',
      entities: [__dirname + '/../../src/**/*.entity{.ts,.js}'],
      namingStrategy: new SnakeNamingStrategy(),
      synchronize: true,
      logging: true,
    });

    // 커넥션 수립
    await dataSource
      .initialize()
      .then(() => {
        console.log('Data Source has been initialized!');
      })
      .catch((error) => {
        console.error('Error during Data Source initialization', error);
      });

    return dataSource;
  };
  ```

  4. 3에서 만든 `DataSource`로 테스트에 필요한 데이터를 생성한다.
  ```ts
  import { DataSource, Repository } from 'typeorm';

  import { User } from '../../src/entity/user.entity';
  import { Category } from '../../src/entity/category.entity';
  import { Expense } from '../../src/entity/expense.entity';

  import { testCategories, testExpenses, testUsers } from './test-data';

  export const setupTestData = async (datasource: DataSource) => {
    const userRepo: Repository<User> = await datasource.getRepository(User);
    const categoryRepo: Repository<Category> = await datasource.getRepository(Category);
    const expenseRepo: Repository<Expense> = await datasource.getRepository(Expense);

    await userRepo.save(userRepo.create(testUsers));
    await categoryRepo.save(testCategories);
    await expenseRepo.save(testExpenses);
  };
  ```

  5. 테스트 파일에서 불러온다.
    - `pg-mem`에서 제공하는 백업 기능을 사용하여 매 테스트 종료 후 다른 테스트 케이스에 영향을 주지 않도록 테스트 데이터를 생성한 시점으로 롤백한다.
  ```ts
  describe('/auth (POST)', () => {
    let app: INestApplication;
    let dataSource: DataSource;
    let memoryDb: IMemoryDb;
    let backup: IBackup;

    beforeAll(async () => {
      // 1. DB 설정
      memoryDb = setupMemoryDb();
      // 2. 연결 설정된 dataSource를 가져옴
      dataSource = await initializeDataSource(memoryDb);
      // 3. 테스트에 필요한 데이터 생성
      await setupTestData(dataSource);

      const moduleFixture: TestingModule = await Test.createTestingModule({
        imports: [InMemoryTestingModule],
      })
        .overrideProvider(DataSource)
        .useValue(dataSource)
        .compile();

      app = moduleFixture.createNestApplication();
      await app.init();

      // NOTE: datasource initialize 한 시점의 데이터를 백업합니다.
      backup = memoryDb.backup();
    });

    afterEach(async () => {
      // NOTE: 매 테스트 종료 후 백업한 데이터로 ROLLBACK 합니다.
      backup.restore();
    });

    afterAll(async () => {
      // NOTE: 모든 테스트 종료 후 앱을 종료합니다.(+ connection closed)
      await app.close();
    });
  });
  ```

- 실행 결과
  - `{ logging: true }` 옵션을 통해 실행된 쿼리를 로그로 확인할 수 있었고, 앱을 실행할 때와 동일하게 자동으로 테이블이 생성되고 지정한 테스트 데이터도 생성된다.

    <img width="700px" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/161a9acd-d22f-4667-923d-323aae2fb463">

- 결과
  1. 테스트 수행 시간이 약 `37%` 감소했다.
  
      <table>
        <tr>
          <td><img width="200px" src="https://github.com/user-attachments/assets/89712aff-c669-4976-846f-999cb5cb7439"></td>
          <td><img width="200px" src="https://github.com/user-attachments/assets/e5ac08a6-d463-46d4-9e85-aaddcb2b9587"></td>
        </tr>
      </table>

  2. 개발 환경의 데이터베이스에 영향을 주지 않으면서 테스트 데이터를 생성 및 초기화 가능하다.

      - 테스트를 위한 별도의 데이터베이스를 만들지 않아도 된다.
      - 미리 지정한 테스트 데이터를 매 테스트마다 생성하고, 테스트 종료 후 처음에 테스트를 생성했던 상태로 롤백(rollback)할 수 있다.

- 단점
  - `join` 후 조회 결과를 엔티티가 아니라 raw 값으로 결과를 받아오는 쿼리에 대해서 특정 컬럼 값이 `null`로 나오는 현상이 발생했다. 
  - 실제 데이터베이스 연결 후 `API` 요청 테스트에서는 발생하지 않는 현상이라 조금 더 확인이 필요한 부분이다.(내가 테스트 코드 또는 비즈니스 로직을 잘못 작성한 것인지, `pg-mem`의 문제인지 아직 잘 모르겠다.)
  - 직접 요청을 날려서 잘 동작하는 것은 확인하였으므로 해당 부분만 주석 처리 후 테스트 통과될 수 있도록 조치해두었다.
<br>

## 1-2. TypeORM
### ✨ 엔티티 `id`의 타입이 `uuid`일 때 자동 생성하기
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

### ✨ `upsert()`의 한계
- 다중 컬럼 유니크 제약 조건이 걸린 컬럼들에 대한 `ON CONFLICT` 구문이 동작하지 않는다.
- `upsert()`를 실행하면 `insert into users values() on conflict(col1, col2, ...) do update ...`가 실행된다.
- 각 컬럼에 `unique` 제약 조건이 걸린 경우이거나, `PK` 기준으로만 되는 듯 하다.
- 해결 방법
  - 해결하고자 하는 것 : 다중 컬럼 유니크 제약 조건이 걸린 컬럼들 기준으로, 없으면 insert 있으면 update를 하고 싶다.
  1. `find()` 후 없으면 `save()` 있으면 `update()`
  2. `save()` 후 에러가 발생하면 예외처리 부분에서 `update()`
  3. `PostgreSQL` 쿼리 중에 `on conflict on contraints [제약조건이름]` 이런식으로 작성할 수도 있는 것 같은데,,, 이건 되는지 확인해봐야겠다. [[참고]](https://mine-it-record.tistory.com/342)

<br>

### ✨ `remove()`와 `delete()`의 차이
- `remove()`는 엔티티로 삭제한다.
- `delete()`는 조건으로 삭제한다.

<br>

### ✨ `TypeORM`으로 `SubQuery` 사용하기
- 원본 쿼리
```sql
SELECT
    "category_ratios"."categoryId" AS "categoryId",
    AVG(ratio) AS "avgPercentage"
FROM (
    SELECT
        "b"."year" AS "year",
        "b"."month" AS "month",
        "bc"."category_id" AS "categoryId",
        AVG("bc"."amount" * 100 / "b"."total_amount") AS "ratio"
    FROM
        "budgets" "b"
        INNER JOIN "budget_category" "bc" ON ("bc"."budget_id" = "b"."id") AND ("b"."id" = "bc"."budget_id")
    WHERE
        "b"."user_id" = '988028bb-8368-4bf0-b702-c3a9ca078ebe'
        AND TO_DATE("b"."year" || '-' || "b"."month", 'YYYY-MM') >= TO_DATE('2023-03', 'YYYY-MM') - INTERVAL '6 months'
        AND TO_DATE(year || '-' || month, 'YYYY-MM') < TO_DATE('2023-03', 'YYYY-MM')
    GROUP BY
        "b"."year",
        "b"."month",
        "bc"."category_id"
    ) "category_ratios"
GROUP BY
    "category_ratios"."categoryId";
```

<br>

- `TypeORM`의 `QueryBuilder` 사용하여 `SubQuery` 만들기
  - `QueryBuilder`를 `from()`의 콜백함수 파라미터로 전달한다. 
  - `from()`의 두번째 파라미터는 `SubQuery` 결과의 별칭이다.
```ts
this.dataSource
  .createQueryBuilder()
  .select('"category_ratios"."categoryId"', 'categoryId')
  .addSelect('AVG("category_ratios"."ratio")', 'avgRatio')
  .from((qb) => {
    return qb
      .select('b.year', 'year')
      .addSelect('b.month', 'month')
      .addSelect('bc.categoryId', 'categoryId')
      .addSelect('AVG(bc.amount * 100 / b.totalAmount)', 'ratio')
      .from(Budget, 'b')
      .innerJoin('b.budgetCategories', 'bc', 'b.id = bc.budgetId')
      .where(`b.userId = '${userId}'`)
      .andWhere(
        `TO_DATE(b.year || '-' || b.month, 'YYYY-MM') >= TO_DATE('${year}-${month}', 'YYYY-MM') - interval '6 months'`,
      )
      .andWhere(
        `TO_DATE(year || '-' || month, 'YYYY-MM') < TO_DATE('${year}-${month}', 'YYYY-MM')`,
      )
      .groupBy('b.year')
      .addGroupBy('b.month')
      .addGroupBy('bc.categoryId');
  }, 'category_ratios')
  .groupBy('"category_ratios"."categoryId"')
  .getRawMany();
```

<br>

### ✨ `TypeORM` + `PostgreSQL` 타임존
- 데이터가 생성, 수정, 삭제될 때는 PostgreSQL에 설정된 타임존 기준으로 데이터가 들어간다.
- 데이터를 조회할 때는 UTC로 반환된다.
- `Node`, `TypeORM`, `PostgreSQL`, `Docker`의 타임존 관련 변수를 모두 변경해봤는데 결과가 위와 동일했다.
- 만약 예를 들어, 데이터를 한국 시간 기준으로 반환해달라는 요구사항이 생긴다면 날짜/시간 관련 라이브러리(`day.js`, `js-joda` 등)를 사용해서 데이터를 응답하기 전에 변환해줘야 할 것 같다.
  - 참고 자료
    - [js-joda 로 TypeORM Date 타입 대체하기 (with NestJS)](https://jojoldu.tistory.com/600)

<br>

## 1-3. PostgreSQL
### ✨ `INNER JOIN` vs `LEFT JOIN`
- `INNER JOIN`
  - 두 테이블 간에 일치하는 행만 선택한다.
  - 한 쪽 테이블에는 해당하는 값이 있지만 다른 쪽 테이블에는 일치하는 값이 없으면 그 행은 결과에서 제외된다.
- `LEFT JOIN`
  - 왼쪽 테이블의 모든 행과 오른쪽 테이블의 일치하는 행을 선택한다.
  - 오른쪽 테이블에 일치하는 값이 없는 경우에도 왼쪽 테이블의 모든 행이 결과에 포함된다.
  - 오른쪽 테이블의 일치하지 않는 열은 `NULL`로 표시된다.
- 어느 쪽을 기준으로 조인해야 할까?
  - 일반적으로 INNER JOIN은 두 테이블 간 교집합을 구하는 연산이므로 결과가 적은 테이블 기준으로 하는 것이 더 빠를 수 있다. 어느 쪽을 기준으로 하든 결과는 같다.
  - LEFT JOIN은 쿼리 의도에 따라 달라질 수 있다. 다만 결과에 NULL이 포함될 수 있으므로 되도록 외래키에 NULL을 허용하지 않도록 설계하여 LEFT JOIN을 피하는 것이 좋다.
- 참고 자료
  - GPT
  - [SQL 성능을 높이는 5가지 방법](https://dataonair.or.kr/db-tech-reference/d-lounge/expert-column/?mod=document&uid=53567)

<br>

## 1-4. JavaScript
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

## 1-5. Docker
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

### ✨ 빌드 결과 및 생각해봐야 할 것
- `Multi Stage Build` 결과
  - 멀티 스테이지 활용 전/후를 비교했을 때 이미지 크기를 약 `100MB` 정도 줄일 수 있었다.(`1.35GB` -> `1.24GB`)

    <img width="978" alt="스크린샷 2023-11-26 오후 5 28 02" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/cd49f04f-bfbb-48f1-ac1a-10d6a5282877">
    <img width="973" alt="스크린샷 2023-11-26 오후 5 31 57" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/63ad5309-6e0b-4177-a117-e2860d2cb211">

  - 앱 실행에 필요한 파일들만 남은 이미지 내부 디렉토리

    <img width="275" alt="스크린샷 2023-11-22 오후 5 30 30" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/3ebd0c88-f5c6-4837-9023-27271156caaa">


- **프로덕션 환경에서 환경 변수 파일`.env`이 컨테이너 안에 들어있는게 보안상 괜찮을까?**
  - `GPT` 피셜로는 테스트나 로컬 개발 환경이 아니라면 `.env` 파일 말고 다르게 관리하는 게 좋다고 한다.
- `GPT` 피셜 대안
  1. `Docker Compose`의 `env_file` 옵션을 사용하여 `.env` 파일을 컨테이너에 전달한다.
  2. `EC2` 인스턴스의 환경 변수 또는 `Docker Compose` 파일의 `environment` 섹션을 사용하여 환경 변수를 직접 설정한다.
  3. `Kubernetes` 또는 `Docker Swarm`과 같은 오케스트레이션 도구를 사용하는 경우 `ConfigMap` 또는 `Secrets`를 활용한다.

<br>

### ✨ `Docker Hub`에 이미지 올리기
1. `Docker Hub` 홈페이지에서 로그인 후, `create repository` 를 통해 이미지를 업로드할 `repository`를 만든다.
2. 터미널에서 해당 `Docker Hub` 계정에 로그인한다.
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

### ✨ `Docker`로 앱 빌드 후 다른 컨테이너 접근 안 될 때 해결 방법
```bash
Error: connect ECONNREFUSED 127.0.0.1:5432
```
- 로컬 개발 환경에서 데이터베이스를 `docker-container`로 실행 중이고, Docker로 앱 빌드 후 실행 시 데이터베이스 커넥션 연결이 안 될 때 위와 같은 에러가 발생한다.
- 원인
  - `Docker`는 실행 환경을 격리시키기 때문에 앱이 실행 중인 컨테이너의 호스트, 데이터베이스가 실행 중인 컨테이너의 호스트가 다르다.
  - 앱 빌드할 때 데이터베이스의 호스트를 `localhost`로 지정했다면 앱 실행 환경의 로컬 호스트에는 데이터베이스가 실행되지 않으므로 커넥션 에러가 발생한다.
- 해결 방법
  - `localhost`가 아니라 `host.docker.internal`로 지정해준다.
  - 이렇게 하면 컨테이너에서 호스트 머신의 `localhost`에 접근할 수 있다.
  - `Docker Compose`를 사용하면 따로 설정해주지 않아도 컨테이너끼리 연결되지만, 프로덕션에서는 데이터베이스를 같은 네트워크에 두지 않기 때문에 테스트 할 때만 이용해 볼 수 있을 것 같다.
- 참고 자료
  - [sequlize에서 docker postgresql 연결오류(HostNotFoundError [SequelizeHostNotFoundError]: getaddrinfo ENOTFOUND docker-db)](https://jonyo.tistory.com/153)
  - [[Docker] Docker 컨테이너에서 호스트 머신의 로컬호스트에 접속하는 방법(host.docker.internal)](https://kimjingo.tistory.com/239)

<br>

## 1-6. `AWS`
### ✨ `EC2`, `RDS` 프리티어 무료 혜택 정리
- `EC2`
  - 12개월동안 매월 750시간
  - `SLES t2.micro` 또는 `t3.micro`
- `RDS`
  - 12개월동안 매월 750시간
  - `MySQL`, `PostgreSQL`, `MariaDB`
  - `AZ db.t2.micro`, `db.t3.micro`, `db.t4g.micro`
  - 범용(SSD) 스토리지 20GB
  - 백업 및 스냅샷용 스토리지 20GB

|<img width="287" alt="Untitled" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/e76c773c-dabe-4887-99ce-ddddf5230ab5">|<img width="283" alt="1" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/53122ebe-8eaf-4255-9a96-ec1e3ac80588">|
|---|---|

<br>

### ✨ `EC2` 환경 설정 방법
1. 인스턴스 시작
<img width="500" alt="1" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/66eb6f6a-e69d-4ddb-be94-02a5cba6422c">

2. 운영체제 설정 > `Ubuntu 64비트(x86)`
<img width="500" alt="2" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/cf1bd7f2-da60-4d06-b9e2-a381abea1d8f">

3. 인스턴스 유형 설정 > `t2.micro`
<img width="500" alt="3" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/64a89b4e-7848-46f0-b247-822ba7ebed40">

4. 키 페어 생성 > `PC`에 저장
<img width="500" alt="4" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/b9fe72b2-8538-4cc8-b74c-e5cc6682d37c">

5. 네트워크 설정 > 보안 그룹 설정 & `Allow SSH traffic from 내 IP`
<img width="500" alt="5" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/334978da-65ad-41e9-8393-e86dfda8e24c">

6. 스토리지 구성 후 인스턴스 생성
<img width="500" alt="6" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/3a21ed7f-4fe0-490a-851f-a8fd1022610d">

7. 탄력적 `IP` 생성 및 인스턴스에 적용
<img width="500" alt="7" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/bdbee226-df42-4650-b98d-9cfdabb05d9d">

8. 로컬에서 접속 테스트
- EC2 보안 그룹에서 인바운드 규칙 추가 후 진행
  - 유형 - `SSH` / 프로토콜 - `TCP` / 포트 범위 - 22
```bash
ssh -i "키페어 파일명.pem" ubuntu@[탄력적 IP]
```

- 결과

  <img width="500" alt="8" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/c105b3cc-cb6a-4edc-b383-da2d432e6056">

<br>

### ✨ `RDS` 환경 설정 방법
1. 데이터베이스 생성

  <img width="500" alt="1" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/bb7f9c71-774b-48dc-b54c-7d4dcb730312">

2. 엔진 유형 설정(`PostgreSQL`)

  <img width="500" alt="2" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/2d7de1c9-04e3-4ad1-9828-21cf58d58be4">

3. 엔진 버전 설정
  <img width="500" alt="3" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/1c097dca-14c9-4a8a-b586-75bdda9f0ccd">

4. 템플릿 설정
  <img width="500" alt="7" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/6811eadb-3129-4693-ab1a-f331545ae8c7">

5. `DB` 인스턴스 식별자, 마스터 사용자 이름 및 암호 설정 ⇒ 이걸로 로컬에서 접속 테스트
  <img width="500" alt="4" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/f1cc1219-565c-4565-8593-c86edd773180">

6. 인스턴스 구성 옵션 설정
  <img width="500" alt="5" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/4328d4ab-cb64-4e6c-9651-a0f60b732da9">

7. 스토리지 설정(`20GB`까지가 무료)
  <img width="500" alt="6" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/09dac69f-7cee-4dab-83c9-4350bad0aa40">

<br>

### ✨ `EC2` ↔️ `RDS` 연동 방법
- 참고 자료
  - [[AWS] EC2에서 RDS로 VPC 통신을 어떻게 하나요?](https://support.bespinglobal.com/ko/support/solutions/articles/73000615322--aws-ec2%EC%97%90%EC%84%9C-rds%EB%A1%9C-vpc-%ED%86%B5%EC%8B%A0%EC%9D%84-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%98%EB%82%98%EC%9A%94-)
  - [[AWS RDS] EC2와 RDS 연동하기 / EC2에서 RDS 접근하기](https://codesyun.tistory.com/303)

1. `RDS` 보안 그룹 생성
- `EC2`의 `VPC ID`, 서브넷 `ID`, 보안 그룹 기억하기
- `RDS` 보안 그룹 생성
  - `VPC`를 `EC2`의 `VPC ID`로 설정함 => `EC2`와 `RDS`를 동일 `VPC`에 두기 위함이다.

2. `RDS` 보안 그룹에 인바운드 규칙 추가
- `EC2`에서 오는 요청을 받기 위함이다.

  <img width="500" alt="5" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/355d524d-3437-401a-b4a1-463679fe697c">

3. `RDS` > 데이터베이스 > 데이터베이스 선택 > 수정 > 새로 생성한 보안 그룹 설정 > 즉시 적용

<br>

### ✨ `EC2`에서 `Docker` 이미지 실행
1. `SSH`로 접속
```bash
ssh -i "키페어 파일명.pem" ubuntu@[탄력적 IP]
```

2. `Docker` 설치 & 로그인
```bash
sudo snap install docker
sudo docker login -u {액세스 토큰}
```

3. `Docker Hub`에서 이미지 내려받기
```bash
sudo docker pull [username]/[repository]:[태그]
```

4. 이미지 실행
```bash
docker run --name [컨테이너 이름] [이미지 이름]:[태그]
```

5. 결과
<img width="500" alt="1" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/7e1214f7-bfff-4118-b1ea-77607b1c3628">

<br>

### ✨ 로컬 환경에서 접속 방법
- `EC2` 보안 그룹 인바운드 규칙 수정
  - `HTTP` 요청 : 유형 - 사용자 지정 `TCP` / 프로토콜 - `TCP` / 포트 범위 - `Docker` 이미지 실행 컨테이너 포트
  - 데이터베이스 접속 : 유형 - `PostgreSQL` / 프로토콜 - `TCP` / 포트 범위 - `RDS` 포트
  - `SSH` 접속 : 유형 - `SSH` / 프로토콜 - `TCP` / 포트 범위 - 22

    <img width="500" alt="2" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/b6cc527a-35c3-4890-b653-a49b03b026de">

- 소스 코드 수정
```ts
TypeOrmModule.forRootAsync({
  // ...(생략)
  useFactory: () => {
    return {
    // FIXME: RDS DB 접근 시 ssl 인증을 요구함.
    //        개발 단계에서는 ssl 검증을 생략할 수 있으나, 프로덕션 단계에서는 인증서를 쓰는 게 좋다.
      ssl: { rejectUnauthorized: false },
    };
  },
})
```

- 실행 결과
  - `HTTP` 요청 결과

    <img width="500" alt="2" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/c78dcf41-cab8-4177-860f-a593fc9f9020">

  - 데이터베이스 접속 결과(RDS 생성 시 지정한 마스터 아이디와 암호로 접속한다.)

    <img width="500" alt="3" src="https://github.com/dawwson/budget-keeper-be/assets/45624238/3d6ad85a-7da6-411b-a393-ef241b5026ee">

<br>

# 2. Retrospective(with 4L)
## 2023.11.25
- `Liked` 좋았던 것
  - 이전에 왠지 모를 두려움(과금 폭탄, AWS 해킹, 걍 어려울 것 같음...)에 해보지 못했던 AWS를 적용해보는 과정에서, 두려움을 극복하고 하나씩 적용해보니 꽤 즐거웠다.
  - in-memory 데이터베이스 애뮬레이션 라이브러리 적용해본 것도 새롭게 해본 거라 즐거웠다.

- `Learned` 배운 것
  - 위 TIL에 적은 모든 것.
  - AWS 보안 그룹, VPC, SSH 접속 등과 같은 것들에 대해 알게 되었다.
  - 두려움을 극복하면 즐거운 일을 할 기회가 생긴다.

- `Lacked` 부족했던 것
  - 계속 계획했던 일정에서 생각보다 더 오래 걸려 다른 일정들이 딜레이가 됐다.
  - 시간에 쫓기다 보니 코드 리팩터 할 게 산더미다.
  - 데이터베이스 마이그레이션 코드를 작성 못했다.

- `Longed for` 바라는 것
  - 과금에 대한 걱정만 없다면 GitHub Actions를 사용하여 배포 자동화를, 그리고 브랜치 Merge 전 테스트 자동화 하는 워크플로우를 만들어보고 싶다. 
  - Docker 빌드 이미지 크기가 1GB가 넘어가는데, GitHub Actions는 개인 무료 계정에 대해 500MB까지만 무료여서 나중으로 미뤘다...