## Spring 내장 JSON 파서인 Jackson 설정과 관련하여

@Bean<br>
public ObjectMapper objectMapper(Jackson2ObjectMapperBuilder builder) {<br>
&nbsp;&nbsp;ObjectMapper objectMapper = builder.createXmlMapper(false).build();<br>
&nbsp;&nbsp;objectMapper.setPropertyNamingStrategy(<br>
&nbsp;&nbsp;&nbsp;&nbsp;PropertyNamingStrategy.CAMEL_CASE_TO_LOWER_CASE_WITH_UNDERSCORES<br>
&nbsp;&nbsp;);<br>
&nbsp;&nbsp;objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);<br>
&nbsp;&nbsp;return objectMapper;<br>
}


- @Configuration 어노테이션이 붙은 클래스 혹은 @SpringApplication 안에서 Jackson2ObjectMapperBuilder -> ObjectMapper 타입으로 주입할 수 있다.

- createXmlMapper: true면 XML, false면 JSON 파서 생성

- setPropertyNamingStrategy(PropertyNamingStrategy.CAMEL_CASE_TO_LOWER_CASE_WITH_UNDERSCORES): DTO 클래스 <-> JSON 간의 변환 규칙 설정, deprecated 되었으나 Spring에 내장된 Jackson의 버전에 따라 신규약인 PropertyNamingStrategy.SNAKE_CASE는 동작하지 않을 수 있음.

- configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false): DTO 클래스에 해당 프로퍼티가 없을 경우 true면 에러, false면 무시