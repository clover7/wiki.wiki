**********Retrofit 2.0**********
0. 해당 Library Gradle 추가 
CONVERTERS
1. 호출할 HTTP API를 interface로 선언
2. Retrofit 인스턴스를 생성하고, 해당 웹서비스 정보와 변환 형식을 설정.  
3. Interface에 선언한 서비스호출
4. 비동기방식으로 웹서비스 호출
5. Retrun값을 객체나 map 중 설정 가능하다. 
INTRO
 
Square라는 회사에서 만든 REST API통신을 위한 Android/JAVA 라이브러리
- Annotations 기반으로 주소와 연결 방식을 정의.
URL parameter replacement and query parameter support
Object conversion to request body (e.g., JSON, protocol buffers)
Multipart request body and file upload
Note: This site is still in the process of being expanded for the new 2.0 APIs.

0. 해당 Library Gradle 추가 
 gradle 
 dependencies { 
    compile 'com.squareup.retrofit2:retrofit:2.0.1' 
    compile 'com.squareup.retrofit2:converter-jackson:2.0.1' 
}
기본적으로 retrofit 이 있지만, 변환형식들을 제공하는 것은 추가로 import해줘야 한다. 
CONVERTERS
By default, Retrofit can only deserialize HTTP bodies into OkHttp's ResponseBody type and it can only accept its RequestBody type for @Body.
Converters can be added to support other types. Six sibling modules adapt popular serialization libraries for your convenience.
Gson: com.squareup.retrofit2:converter-gson
Jackson: com.squareup.retrofit2:converter-jackson
Moshi: com.squareup.retrofit2:converter-moshi
Protobuf: com.squareup.retrofit2:converter-protobuf
Wire: com.squareup.retrofit2:converter-wire
Simple XML: com.squareup.retrofit2:converter-simplexml
Scalars (primitives, boxed, and String): com.squareup.retrofit2:converter-scalars
Here's an example of using the JacksonConverterFactory class to generate an implementation of the GitHubService interface which uses Gson for its deserialization.
 
/**
 * onFailure : No suitable constructor found for type
 * [simple type, class com.clover.seishun.hiandroid.Network.RetrofitLibraryActivity$Contributor]:
 * can not instantiate from JSON object
 * (missing default constructor or creator, or perhaps need to add/enable type information?)
 *
 * //jackson 은 파라미터가 없는 생성자를 생성해서 초기화 해줘야 한다*/
 
Retrofit retrofit = new Retrofit.Builder()
        .baseUrl(GIT_API_URL)
        .addConverterFactory(JacksonConverterFactory.create())
        .build();
 
1. 호출할 HTTP API를 interface로 선언
public interface GitHub {
@GET("/repos/{owner}/{repo}/contributors")
Call<List<Contributor>> contributors(
@Path("owner") String owner,
@Path("repo") String repo); 
 
@GET("/omni/level/")
Call<HashMap<String, Object>> youngInit(
    @Header("svcAuthKey") String svcAuthKey,
    @Header("mbrId") String mbrId);
}
 
위에는 기본 GET형식에 PathValue로 접근  / 아래는 청소년 API에서 사용했던 Header에 파라미터 담아서 보내는 것으로 접근 
 
2. Retrofit 인스턴스를 생성하고, 해당 웹서비스 정보와 변환 형식을 설정.  
Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(API_URL)
                .addConverterFactory(JacksonConverterFactory.create())
                .build(); 
   // Create an instance of our GitHub API interface.
   GitHub github = retrofit.create(GitHub.class);`
 
3. Interface에 선언한 서비스호출
 (PARAM : SVC_AUTH_KEY, MBRID)
Call<HashMap<String,Object>> callyoungInit = github.youngInit(SVC_AUTH_KEY, MBRID);
 
4. 비동기방식으로 웹서비스 호출
동기식(call.excute()) : 한 번 호출하고 다시 요청할 수 없음. 'java.lang.IllegalStateException: Already executed. ' 에러가 발생한다. 따라서 똑같은 것을 보낼 경우에는 .clone().excute() 하거나, 아니면 비동기식 방식을 채택하는 것이 좋다.   
비동기식 :  call.enqueue()

callyoungInit.enqueue(new Callback<HashMap<String,Object>>() {
    @Override
    public void onResponse(Call<HashMap<String,Object>> call, Response<HashMap<String,Object>> response) {
        if (!response.isSuccessful()) {
            result += "error response, no access to resource?";
            System.out.println(call.request().url() + ": failed: " + response.code());
            return;
        } else {
            // tasks available
            result += "tasks available : " + response.message() + " \n"
                    + "raw : " + response.raw() + " \n"
                    + "body : " + response.body();
            parseJSONData(response.body());
        }
        Log.d(TAG, ">> onResponse : " + result);
        mProgress.dismiss();
    }
 
    @Override
    public void onFailure(Call<HashMap<String, Object>> call, Throwable t) {
        result += t.getMessage();
        Log.d(TAG, ">> onFailure : " + result);
    }
});
5. Retrun값을 객체나 map 중 설정 가능하다. 
객체로 하는 경우에는 VO를 생성한다. 
json결과값에 따라 pojo를 생성해주는 사이트도 있으니 참고.. (http://www.jsonschema2pojo.org/)
 
Related
Retrofit http://square.github.io/retrofit/
Retrofit 2 https://realm.io/kr/news/droidcon-jake-wharton-simple-http-retrofit-2/
Updated Retrofit 2.0 http://inthecheesefactory.com/blog/retrofit-2.0/en