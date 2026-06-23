# BÀI 5: Sáng tạo

## Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter

## 1. Ý đồ thiết kế quy trình 3 bước

Trong hệ thống tài chính **SafePay**, Rate Limiter không chỉ là một đoạn code đếm số request mà còn là một cơ chế bảo vệ API Gateway trước lạm dụng API và tấn công DDoS. Nếu yêu cầu AI viết code ngay, AI có thể sinh ra giải pháp chỉ chạy đúng trên một máy chủ đơn lẻ nhưng sai khi triển khai nhiều server.

Vì vậy, em thiết kế quy trình 3 bước. Bước 1 dùng AI để so sánh thuật toán Rate Limiting. Bước 2 kiểm tra tình huống hệ thống chạy phân tán trên nhiều máy chủ và chọn Redis làm bộ đếm tập trung. Bước 3 mới yêu cầu AI sinh mã nguồn Spring Boot hoàn chỉnh có Redis, xử lý lỗi Redis và logging.

---

## 2. Prompt Bước 1 - Tư vấn và lựa chọn thuật toán

```text
Bạn là System Architect chuyên thiết kế API Gateway cho hệ thống tài chính.

Tôi đang xây dựng Rate Limiter cho ứng dụng SafePay.

Quy tắc nghiệp vụ:
- Mỗi API Key chỉ được phép gửi tối đa 100 requests trong vòng 1 phút.
- Nếu vượt giới hạn, hệ thống trả về HTTP 429 Too Many Requests.

Hãy tư vấn ít nhất 2 thuật toán Rate Limiting phổ biến trong Java, ví dụ:
- Fixed Window
- Token Bucket
- Sliding Window nếu cần

Yêu cầu:
1. Giải thích ngắn gọn cách hoạt động của từng thuật toán.
2. Lập bảng so sánh ưu điểm, nhược điểm, độ chính xác, độ phức tạp triển khai và tình huống phù hợp.
3. Đề xuất thuật toán phù hợp nhất cho SafePay ở phiên bản đầu tiên và giải thích lý do.
```

---

## 3. Prompt Bước 2 - What-if Distributed Scenario

```text
Tiếp tục với bài toán Rate Limiter cho SafePay.

Giả định hệ thống API Gateway chạy trên cụm 3 máy chủ sau Load Balancer. Nếu mỗi server tự lưu biến đếm request trong local memory, số lượng request thực tế của một API Key có thể bị tính sai vì request được phân phối sang nhiều máy khác nhau.

Hãy phân tích:
1. Vì sao local memory không phù hợp trong hệ thống phân tán.
2. Vì sao Redis phù hợp để làm kho lưu trữ tập trung cho bộ đếm Rate Limiting.
3. Thiết kế luồng xử lý Rate Limiter dùng Redis.
4. Cách đặt Redis key, cách tăng counter và cách đặt TTL 60 giây.
5. Rủi ro cần lưu ý: Redis downtime, race condition, retry, và key tự hết hạn.
```

---

## 4. Prompt Bước 3 - Code Generation with CoT

```text
Bạn là Senior Java Developer chuyên xây dựng API Gateway bằng Spring Boot.

Hãy viết mã nguồn Java Spring Boot triển khai Distributed Rate Limiter cho SafePay bằng Spring Data Redis.

Quy tắc nghiệp vụ:
- Mỗi API Key tối đa 100 requests trong vòng 1 phút.
- Nếu vượt quá giới hạn, trả về HTTP 429 Too Many Requests.

Yêu cầu CoT:
Trước khi viết code, hãy trình bày ngắn gọn các bước xử lý:
1. Lấy API Key từ request header X-API-KEY.
2. Tạo Redis key theo API Key.
3. Tăng counter trong Redis.
4. Nếu là request đầu tiên thì đặt TTL 60 giây.
5. Nếu counter > 100 thì chặn request.
6. Nếu Redis lỗi, ghi log và dùng fallback an toàn.

Yêu cầu kỹ thuật:
- Sử dụng Spring Boot.
- Sử dụng Spring Data Redis với StringRedisTemplate.
- Viết RateLimitService để xử lý logic kiểm tra giới hạn.
- Viết RateLimitFilter kế thừa OncePerRequestFilter để chặn request.
- Sử dụng Lombok @RequiredArgsConstructor và @Slf4j.
- Bắt RedisConnectionFailureException.
- Fallback: fail-closed, tức nếu Redis sập thì từ chối request để bảo vệ hệ thống tài chính.
- Trình bày mã nguồn Java hoàn chỉnh.
```

---

## 5. Minh chứng thực tế - Log chat 3 lượt

````markdown
# Lượt chat 1 - So sánh thuật toán Rate Limiting

## User

```text
Bạn là System Architect chuyên thiết kế API Gateway cho hệ thống tài chính.

Tôi đang xây dựng Rate Limiter cho ứng dụng SafePay.

Quy tắc nghiệp vụ:
- Mỗi API Key chỉ được phép gửi tối đa 100 requests trong vòng 1 phút.
- Nếu vượt giới hạn, hệ thống trả về HTTP 429 Too Many Requests.

Hãy tư vấn ít nhất 2 thuật toán Rate Limiting phổ biến trong Java, ví dụ:
- Fixed Window
- Token Bucket
- Sliding Window nếu cần

Yêu cầu:
1. Giải thích ngắn gọn cách hoạt động của từng thuật toán.
2. Lập bảng so sánh ưu điểm, nhược điểm, độ chính xác, độ phức tạp triển khai và tình huống phù hợp.
3. Đề xuất thuật toán phù hợp nhất cho SafePay ở phiên bản đầu tiên và giải thích lý do.
```

## AI

```text
Có thể cân nhắc 3 thuật toán phổ biến:

1. Fixed Window
Fixed Window chia thời gian thành các cửa sổ cố định, ví dụ mỗi 1 phút. Với mỗi API Key, hệ thống đếm số request trong cửa sổ hiện tại. Nếu số request vượt 100 thì trả về HTTP 429.

2. Token Bucket
Token Bucket xem mỗi request như việc tiêu thụ một token. Token được nạp lại theo tốc độ cố định. Nếu bucket còn token thì request được chấp nhận, nếu hết token thì request bị từ chối.

3. Sliding Window
Sliding Window tính số request trong khoảng thời gian trượt, ví dụ 60 giây gần nhất. Cách này chính xác hơn Fixed Window vì không phụ thuộc ranh giới phút cố định.
```

```markdown
| Thuật toán | Ưu điểm | Nhược điểm | Độ chính xác | Độ phức tạp | Phù hợp |
|---|---|---|---|---|---|
| Fixed Window | Dễ hiểu, dễ triển khai với Redis INCR + TTL | Có thể cho phép burst ở ranh giới giữa hai phút | Trung bình | Thấp | Giai đoạn đầu, yêu cầu 100 request/phút đơn giản |
| Token Bucket | Cho phép burst có kiểm soát, linh hoạt hơn | Cần tính toán số token được refill | Cao | Trung bình | API cần giới hạn mềm và cho phép burst hợp lý |
| Sliding Window | Chính xác hơn Fixed Window | Cần lưu timestamp hoặc cấu trúc dữ liệu phức tạp hơn | Cao | Trung bình đến cao | Hệ thống yêu cầu kiểm soát request rất chính xác |
```

```text
Với SafePay phiên bản đầu tiên, Fixed Window là lựa chọn phù hợp vì quy tắc nghiệp vụ đang rất rõ: 100 requests trong 1 phút. Thuật toán này đơn giản, dễ kiểm thử, dễ triển khai bằng Redis và đủ tốt cho giai đoạn ban đầu. Khi hệ thống yêu cầu chính xác hơn, có thể nâng cấp lên Sliding Window hoặc Token Bucket.
```

# Lượt chat 2 - Phân tích kịch bản phân tán với Redis

## User

```text
Tiếp tục với bài toán Rate Limiter cho SafePay.

Giả định hệ thống API Gateway chạy trên cụm 3 máy chủ sau Load Balancer. Nếu mỗi server tự lưu biến đếm request trong local memory, số lượng request thực tế của một API Key có thể bị tính sai vì request được phân phối sang nhiều máy khác nhau.

Hãy phân tích:
1. Vì sao local memory không phù hợp trong hệ thống phân tán.
2. Vì sao Redis phù hợp để làm kho lưu trữ tập trung cho bộ đếm Rate Limiting.
3. Thiết kế luồng xử lý Rate Limiter dùng Redis.
4. Cách đặt Redis key, cách tăng counter và cách đặt TTL 60 giây.
5. Rủi ro cần lưu ý: Redis downtime, race condition, retry, và key tự hết hạn.
```

## AI

```text
1. Vì sao local memory không phù hợp

Trong hệ thống có 3 server, mỗi server có bộ nhớ riêng. Nếu API Key A gửi 100 request vào server 1, 100 request vào server 2 và 100 request vào server 3, tổng thực tế là 300 request/phút. Tuy nhiên, từng server chỉ thấy 100 request nên không chặn. Điều này làm Rate Limiter bị sai lệch.

2. Vì sao Redis phù hợp

Redis là kho lưu trữ tập trung, tốc độ cao và hỗ trợ TTL. Tất cả instance API Gateway cùng tăng một counter trong Redis, nên số request của mỗi API Key được đếm thống nhất trên toàn hệ thống.

3. Luồng xử lý

- Client gửi request kèm X-API-KEY.
- API Gateway tạo Redis key từ API Key.
- Gọi INCR để tăng số request.
- Nếu counter bằng 1, đặt TTL 60 giây.
- Nếu counter lớn hơn 100, trả về HTTP 429.
- Nếu counter nhỏ hơn hoặc bằng 100, cho request đi tiếp.

4. Redis key

Có thể dùng key:
safepay:rate-limit:{apiKey}

TTL:
60 giây.

Counter:
Dùng INCR vì Redis INCR là thao tác atomic, giúp giảm race condition khi nhiều request đến cùng lúc.

5. Rủi ro

- Redis downtime: cần quyết định fail-open hoặc fail-closed.
- Race condition: INCR đã atomic, nhưng INCR và EXPIRE là hai lệnh riêng nên có thể cân nhắc Lua Script trong production.
- Retry: retry quá nhiều có thể làm Redis quá tải.
- Key tự hết hạn: TTL giúp Redis tự xóa key cũ sau 60 giây.
```

# Lượt chat 3 - Sinh mã nguồn Rate Limiter với Redis

## User

```text
Bạn là Senior Java Developer chuyên xây dựng API Gateway bằng Spring Boot.

Hãy viết mã nguồn Java Spring Boot triển khai Distributed Rate Limiter cho SafePay bằng Spring Data Redis.

Quy tắc nghiệp vụ:
- Mỗi API Key tối đa 100 requests trong vòng 1 phút.
- Nếu vượt quá giới hạn, trả về HTTP 429 Too Many Requests.

Yêu cầu CoT:
Trước khi viết code, hãy trình bày ngắn gọn các bước xử lý:
1. Lấy API Key từ request header X-API-KEY.
2. Tạo Redis key theo API Key.
3. Tăng counter trong Redis.
4. Nếu là request đầu tiên thì đặt TTL 60 giây.
5. Nếu counter > 100 thì chặn request.
6. Nếu Redis lỗi, ghi log và dùng fallback an toàn.

Yêu cầu kỹ thuật:
- Sử dụng Spring Boot.
- Sử dụng Spring Data Redis với StringRedisTemplate.
- Viết RateLimitService để xử lý logic kiểm tra giới hạn.
- Viết RateLimitFilter kế thừa OncePerRequestFilter để chặn request.
- Sử dụng Lombok @RequiredArgsConstructor và @Slf4j.
- Bắt RedisConnectionFailureException.
- Fallback: fail-closed, tức nếu Redis sập thì từ chối request để bảo vệ hệ thống tài chính.
- Trình bày mã nguồn Java hoàn chỉnh.
```

## AI

```text
Các bước xử lý:

1. Lấy API Key từ header X-API-KEY.
2. Nếu thiếu API Key thì trả về HTTP 401.
3. Tạo key Redis: safepay:rate-limit:{apiKey}.
4. Gọi increment để tăng counter.
5. Nếu counter = 1 thì đặt TTL 60 giây.
6. Nếu counter > 100 thì trả về HTTP 429.
7. Nếu Redis lỗi, ghi log lỗi và fail-closed để bảo vệ hệ thống.
```

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.RedisConnectionFailureException;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;

@Service
@RequiredArgsConstructor
@Slf4j
public class RateLimitService {

    private static final long MAX_REQUESTS = 100;
    private static final Duration WINDOW_DURATION = Duration.ofSeconds(60);
    private static final String KEY_PREFIX = "safepay:rate-limit:";

    private final StringRedisTemplate redisTemplate;

    public boolean isAllowed(String apiKey) {
        String key = KEY_PREFIX + apiKey;

        try {
            Long currentCount = redisTemplate
                    .opsForValue()
                    .increment(key);

            if (currentCount == null) {
                log.error("Redis returned null counter for apiKey={}", apiKey);
                return false;
            }

            if (currentCount == 1) {
                redisTemplate.expire(key, WINDOW_DURATION);
            }

            if (currentCount > MAX_REQUESTS) {
                log.warn(
                        "Rate limit exceeded: apiKey={}, count={}",
                        apiKey,
                        currentCount
                );
                return false;
            }

            return true;

        } catch (RedisConnectionFailureException exception) {
            log.error(
                    "Redis connection failed while checking rate limit for apiKey={}",
                    apiKey,
                    exception
            );

            return false;
        } catch (RuntimeException exception) {
            log.error(
                    "Unexpected rate limit error for apiKey={}",
                    apiKey,
                    exception
            );

            return false;
        }
    }
}
```

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
@RequiredArgsConstructor
@Slf4j
public class RateLimitFilter extends OncePerRequestFilter {

    private static final String API_KEY_HEADER = "X-API-KEY";

    private final RateLimitService rateLimitService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {

        String apiKey = request.getHeader(API_KEY_HEADER);

        if (apiKey == null || apiKey.isBlank()) {
            log.warn("Request missing API key: path={}", request.getRequestURI());
            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.getWriter().write("Missing API Key");
            return;
        }

        boolean allowed = rateLimitService.isAllowed(apiKey);

        if (!allowed) {
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.getWriter().write("Too Many Requests");
            return;
        }

        filterChain.doFilter(request, response);
    }
}
```

```java
import org.springframework.context.annotation.Configuration;

@Configuration
public class RedisConfig {

    /*
     * Cấu hình Redis có thể đặt trong application.yml:
     *
     * spring:
     *   data:
     *     redis:
     *       host: localhost
     *       port: 6379
     *
     * Spring Boot sẽ tự tạo StringRedisTemplate
     * nếu project có dependency spring-boot-starter-data-redis.
     */
}
```

```text
Ghi chú:
- Redis INCR là atomic nên phù hợp cho môi trường nhiều server.
- TTL 60 giây giúp key tự hết hạn sau mỗi cửa sổ thời gian.
- Fail-closed phù hợp với hệ thống tài chính vì khi Redis lỗi, hệ thống ưu tiên an toàn hơn là cho request đi qua không kiểm soát.
- Trong môi trường production, có thể dùng Lua Script để gộp INCR và EXPIRE thành một thao tác atomic hoàn toàn.
```
````

## 6. Kết luận

Quy trình 3 bước giúp giải quyết bài toán Rate Limiter theo hướng có kiểm soát. Trước tiên cần chọn thuật toán phù hợp, sau đó kiểm tra tính đúng trong môi trường phân tán, cuối cùng mới sinh code Spring Boot với Redis. Cách làm này giúp hạn chế rủi ro AI sinh code quá đơn giản, chỉ chạy được trên một server nhưng không phù hợp với hệ thống SafePay thực tế.
