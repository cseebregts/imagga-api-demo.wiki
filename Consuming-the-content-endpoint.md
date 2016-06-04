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

### Handling Basic Authentication
```create-and-configure-okhttp
OkHttpClient client = new OkHttpClient.Builder()
                .addInterceptor(interceptor)
                .authenticator(new Authenticator() {
                    @Override
                    public Request authenticate(Route route, Response response) throws IOException {
                        String credential = Credentials.basic("<your-api-key>", "<your-api-secret>");
                        return response.request().newBuilder()
                                .header("Authorization", credential)
                                .build();
                    }
                })
                .build();

        mRetrofit = new Retrofit.Builder()
                .baseUrl(getString(R.string.him_url))
                .addConverterFactory(GsonConverterFactory.create())
                .client(client)
                .build();