`
public class ApiManager {

    public static final String ACCEPT = "Accept";
    public static final String ACCEPT_HEADER = "application/json";
    public static final String AUTHORIZATION = "Authorization";


    private static final String TAG = "Network";

    private static final String API_ENDPOINT = "https://boatit.infinum.co";

    private static final OkClient OK_CLIENT = new OkClient(new OkHttpClient());

    private static final ExclusionStrategy EXCLUSION = new ExclusionStrategy() {
        @Override
        public boolean shouldSkipField(FieldAttributes f) {
            return f.getDeclaredClass().equals(ModelAdapter.class);
        }

        @Override
        public boolean shouldSkipClass(Class<?> clazz) {
            return false;
        }
    };

    private static final Gson GSON = new GsonBuilder()
            .registerTypeAdapter(Date.class, new DateDeserializer())
            .setExclusionStrategies(EXCLUSION)
            .create();

    private static final GsonConverter GSON_CONVERTER = new GsonConverter(GSON);

    private static final RestAdapter.Log LOG = new RestAdapter.Log() {
        @Override
        public void log(String message) {
            Log.d(TAG, message);
        }
    };

    private static final RestAdapter REST_ADAPTER = new RestAdapter.Builder()
            .setConverter(GSON_CONVERTER)
            .setEndpoint(API_ENDPOINT)
            .setClient(OK_CLIENT)
            .setLog(LOG)
            .setLogLevel(RestAdapter.LogLevel.FULL)
            .build();

    private static final BoatService SERVICE = REST_ADAPTER.create(BoatService.class);

    public static BoatService getService() {
        return SERVICE;
    }
}
`