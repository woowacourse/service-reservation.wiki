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

- 