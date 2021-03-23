
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

import okhttp3.Call;
import okhttp3.MediaType;
import okhttp3.OkHttpClient;
import okhttp3.Request;
import okhttp3.RequestBody;
import okhttp3.Response;
public class OkHttpRequest {
    public static final MediaType JSON = MediaType.parse("application/json; charset=utf-8");
    public static OkHttpClient client = new OkHttpClient();
    public static final String url = "http://localhost:9091/limiter/orderdata";
    private static final ExecutorService exec = Executors.newCachedThreadPool();
    private static int qps = 1000;
    private static Long interval = 10l;
    private static AtomicInteger sumRequest = new AtomicInteger();
    private static Long aCount = 0l;
    private static Long bCount = 0l;
    public static String get(String url) throws IOException {
      Request request = new Request.Builder()
          .url(url)
          .build();

      Response response = client.newCall(request).execute();
      return response.body().string();
    }

    public static void main(String[] args) throws InterruptedException {
        Callable<String> c1 = new Callable<String>() {

            @Override
            public String call() throws Exception {
                while (true){
                    get(OkHttpRequest.url);
                    aCount++;
                    sumRequest.incrementAndGet();
                }
            }
        };
        Callable<String> c2 = new Callable<String>() {

            @Override
            public String call() throws Exception {
                while (true){
                    get(OkHttpRequest.url);
                    bCount++;
                    sumRequest.incrementAndGet();
                }
            }
        };

        List<Callable<String>> list = new ArrayList<Callable<String>>();
        list.add(c1);
        list.add(c2);

        List<Future<String>> futures = exec.invokeAll(list, interval, TimeUnit.SECONDS); //阻塞方法，当所有任务执行完毕，中断或超时时返回。

        for(Future<String> future:futures){
            try {
                System.out.println(future.get());
            } catch (ExecutionException e) {
                System.out.println("异常");
            } catch (CancellationException e) {
                System.out.println("超时");
            }
        }
        System.out.println("qps:"+(aCount+bCount)/interval);
        System.out.println(sumRequest);
        exec.shutdown();
    }
}
