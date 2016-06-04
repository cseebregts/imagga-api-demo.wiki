## Overview

The [content](http://docs.imagga.com/#content) endpoint allows you to upload an image (or video) to Imagga for processing via their other endpoints.

## Create POJO classes to represent the content endpoint response

After a successful image upload, the following example JSON response will be returned. 

```example-content-response
{
    "status": "success",
    "uploaded": [
        {
            "id": "f86af4d8a6f1abec39d828579a6c4004",
            "filename": "image.jpg"
        }
    ]
}
```

We will be using [jsonschema2pojo](http://www.jsonschema2pojo.org/) to auto-generate the POJO (Java) classes we need by using the above example JSON content response.

### Steps
1. Go to [jsonschema2pojo](http://www.jsonschema2pojo.org/).
2. Copy and paste the example content JSON response into the output box.
3. Select JSON for Source type.
4. Select None for Annotation style.
5. Click the Preview button.
6. Copy and paste the generated classes into your project.

### Generated classes

```pojo-uploaded-class
import java.util.HashMap;
import java.util.Map;

public class Uploaded {

    private String id;
    private String filename;
    private Map<String, Object> additionalProperties = new HashMap<String, Object>();

    /**
     *
     * @return
     * The id
     */
    public String getId() {
        return id;
    }

    /**
     *
     * @param id
     * The id
     */
    public void setId(String id) {
        this.id = id;
    }

    /**
     *
     * @return
     * The filename
     */
    public String getFilename() {
        return filename;
    }

    /**
     *
     * @param filename
     * The filename
     */
    public void setFilename(String filename) {
        this.filename = filename;
    }

    public Map<String, Object> getAdditionalProperties() {
        return this.additionalProperties;
    }

    public void setAdditionalProperty(String name, Object value) {
        this.additionalProperties.put(name, value);
    }
}
```

```pojo-content-response-class
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class ContentResponse {

    private String status;
    private List<Uploaded> uploaded = new ArrayList<Uploaded>();
    private Map<String, Object> additionalProperties = new HashMap<String, Object>();

    /**
     *
     * @return
     * The status
     */
    public String getStatus() {
        return status;
    }

    /**
     *
     * @param status
     * The status
     */
    public void setStatus(String status) {
        this.status = status;
    }

    /**
     *
     * @return
     * The uploaded
     */
    public List<Uploaded> getUploaded() {
        return uploaded;
    }

    /**
     *
     * @param uploaded
     * The uploaded
     */
    public void setUploaded(List<Uploaded> uploaded) {
        this.uploaded = uploaded;
    }

    public Map<String, Object> getAdditionalProperties() {
        return this.additionalProperties;
    }

    public void setAdditionalProperty(String name, Object value) {
        this.additionalProperties.put(name, value);
    }
}
```

## Creating a Retrofit instance

Before creating a retrofit instance we need to configure the `OkHttpClient` with Basic Authentication.

Please insert your own API Key and Secret from the Imagga Dashboard after sign-up.
 
```create-and-configure-okhttp
OkHttpClient okHttpClient = new OkHttpClient.Builder().authenticator(new Authenticator() {
                                  @Override
                                  public Request authenticate(Route route, Response response) throws IOException {
                                    String credential = Credentials.basic("<your-api-key>", "<your-api-secret>");
                                    return response.request().newBuilder()
                                                   .header("Authorization", credential)
                                                   .build();
                                }
                            }).build();
```        

We can now create a `Retrofit` instance and add `GsonConverter` for JSON parsing and the newly configured `okHttpClient`
```create-retrofit-instance
Retrofit retrofit = new Retrofit.Builder()
                                .baseUrl("http://api.imagga.com/v1")
                                .addConverterFactory(GsonConverterFactory.create())
                                .client(okHttpClient)
                                .build();
```
## Create an interface and define required endpoint methods
```imagga-interface
public interface ImaggaClient {
    @Multipart
    @POST("/content")
    Call<ContentResponse> uploadImage(@Part("image") RequestBody image);
}
```

## Upload an image

To upload an image we ask `retrofit` to create an instance of the `ImaggaClient` so that we can upload an image.

```create-imagga-client
ImaggaClient imaggaApiClient = retrofit.create(ImaggaClient.class);
```
Using the `imaggaApiClient` we can now upload an image

```upload-an-image
File file = new File("/storage/emulated/0/Pictures/MyApp/test.png");

RequestBody requestBody = new MultipartBuilder()
                                .type(MultipartBuilder.FORM)
                                .addPart(
                                  Headers.of("Content-Disposition", "form-data; name=\"image\""),
                                  RequestBody.create(MEDIA_TYPE_JPG, file))
                                .build();

Call<ResponseBody> call = imaggaApiClient.uploadImage(requestBody);
    call.enqueue(new Callback<ResponseBody>() {
        @Override
        public void onResponse(Call<ResponseBody> call,
                               Response<ResponseBody> response) {
            Log.v("Upload", "success");
        }

        @Override
        public void onFailure(Call<ResponseBody> call, Throwable t) {
            Log.e("Upload error:", t.getMessage());
        }
    });
```