# Kotlinx Serialization

### Json

- 호환성
    - ignoreUnknownKeys
        - 기본값 false
        - JSON 데이터에는 있지만 Kotlin에 정의되지 않은 필드가 있을 때 이를 무시하고 진행할지 여부
    - coerceInputValues
        - 기본값 false
        - 입력 데이터가 부적절할 때 클래스에 정의된 기본값을 강제로 사용
    - allowStructuredMapKeys
        - 기본값 false
        - JSON은 기본적으로 Map의 키로 문자열만 허용하지만, 복잡한 객체나 리스트도 Map 키로 사용할 수 있게 함
- 포맷
    - prettyPrint
        - 기본값 false
        - 들여쓰기와 줄바꿈이 적용됨
    - prettyPrintIndent
        - `“   ”`
        - prettyPrint가 활성화 되었을 때 들여쓰기 문자열 지정
    - encodeDefaults
        - 기본값 false
        - 클래스에 기본값이 설정된 필드를 JSON 결과물에 포함할지 여부
- 데이터 엄격함 제어
    - isLenient
        - 기본값 false
        - JSON 명세에 어긋나는 요소(따옴표 없는 키 등)을 허용할지 결정
    - allowSpecialFloatingPointValues
        - 기본값 false
        - NaN이나 Infinity 같은 특수한 부동 소수점 값을 허용 (표준 JSON은 지원 안함)
    - explicitNulls
        - 기본값 true
        - 값이 null인 필드를 JSON에 명시할지 아니면 생략할지 결정
- 구조적 변환
    - useAlternaitveNames
        - 기본값 true
        - `@JsonNames`를 통해 설정한 대체 이름들을 역직렬화시에 사용할지 여부
    - classDiscriminator
        - 기본값 `”type”`
        - 다형성 직렬화 시, 어떤 클래스인지 구분하기 위해 삽입되는 키의 이름 결정
    - decodeEnumsCaseInsentitive
        - 기본값 false
        - Enum 값을 읽어올 때 대소문자를 구분하지 않고 매핑할지 결정
- 고급 커스텀
    - serializerModule
        - 특정 클래스에 대해 커스텀 Serializer를 전역적으로 등록하거나, 구현체를 연결
    - namingStrategy
        - JsonNamingStrategy를 사용해 Kotlin의 필드명을 JSON의 다른 포맷(예: camelCase → snake_case)로 변환 가능
    - allowTrailingComma
        - JSON 마지막 요소 뒤에 붙는 심표를 허용할지 여부
- 특수 데이터 처리
    - useArrayPolymorphism
        - 기본값 false
        - 다형성 데이터를 처리할 때 배열 형태로 직렬화할지 결정
    - checkAttributes
        - 직렬화 과정에서 필드 속성들이 모델 정의와 일치하는지 더 엄격하게 체크
- 성능
    - allowComments
        - 기본값 false
        - 표준 JSON이 허용하지 않지만, 주석이 포함된 JSON 파싱 가능
- 실험적
    - checkConstraints
        - 기본값 true
        - 직렬화 과정에서 SerialDescriptor에 정의된 제약 사항들을 검증할지 여부

### @SerialName

- 필드 및 클래스 이름 매핑
- 코틀린 코드 내의 이름과 직렬화된 데이터의 이름을 다르게 설정할 때 사용

### @JsonNames

- SerialName과 다르게 여러 개의 JSON 키를 하나의 필드로 매핑 가능

### @Serializable(with = …)

- 코틀린의 value class, data class와 직렬화 할 때, 객체로 감싸지 않고 원시 값 그대로 직렬화 가능

### @Contextual

- 필드의 직렬화 방식을 컴파일 타임이 아닌 런타임 시점의 설정(SerializersModule)에 따라 동적으로 결정하고 싶을 때 사용
- [java.util](java.util) 같은 외부 라이브러리 타입을 다룰 때, 프로젝트마다 다른 포맷을 적용해야 하는 경우 유용

### @Transient

- 특정 필드를 직렬화 과정에서 완전히 제외
- 반드시 기본값을 붙여야 함.

### KSerializer

- 커스텀 Serializer 제작
- 기본적인 직렬화 방식이 마음에 들지 않을 때 직접 읽고 쓰는 로직 구현

### @Required

- 코틀린 필드에 기본값이 있더라도 직렬화된 데이터에 반드시 해당 키가 존재해야 함을 명시

### @EncodeDefault

- encodeDefaults가 false인 상황에서도 특정 필드만큼은 기본값이라도 반드시 JSON에 포함시키고 싶을 때 사용

### Surrogate

- 직렬화가 불가능한 외부 라이브러리 클래스나 클래스 구조가 JSON과 너무 다를 때 중간 매개체를 사용하는 방식
- KSerializer 내부에서 Serializable 클래스를 선언하고 데이터를 옮겨 담은 뒤에 내부에서 변환

### SerialDescriptor

- 클래스가 어떤 필드를 가지고 있는지 메타 데이터를 들여다보기 위한 것
- 자동 문서화 도구나 동적으로 JSON 스키마를 생성할 때 사용