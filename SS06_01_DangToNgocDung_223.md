# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

## 1. Phân tích bối cảnh và lý do cần thiết kế Prompt đa chiều

### 1.1. Bối cảnh bài toán

Hệ thống thương mại điện tử SpeedyCart đang gặp vấn đề nghẽn cổ chai (bottleneck) ở chức năng giỏ hàng tạm thời. Giỏ hàng là thành phần có tần suất đọc/ghi cực kỳ cao — mỗi lần người dùng thêm, xóa, hoặc thay đổi số lượng sản phẩm đều phát sinh truy vấn. Khi toàn bộ thao tác này đổ vào cơ sở dữ liệu quan hệ (SQL Database) truyền thống, hệ thống sẽ bị tăng độ trễ đáng kể, đặc biệt trong giờ cao điểm.

### 1.2. Lý do cần Prompt đa chiều

Bài toán này không có một đáp án duy nhất — nó phụ thuộc vào ngữ cảnh vận hành, mức chấp nhận rủi ro, và nguồn lực kỹ thuật. Vì vậy, một prompt đơn giản kiểu "hãy tối ưu giỏ hàng" sẽ chỉ cho ra kết quả chung chung, thiếu chiều sâu. Cần thiết kế prompt đa chiều vì:

- **Multiple Options:** Cần nhiều phương án để so sánh và lựa chọn dựa trên tiêu chí cụ thể, tránh thiên kiến vào một giải pháp.
- **Trade-offs:** Mỗi phương án đều có ưu/nhược điểm riêng. Bảng so sánh giúp ra quyết định có căn cứ.
- **What-if Scenario:** Cần lường trước các tình huống sự cố (ví dụ: Redis crash) để thiết kế cơ chế dự phòng, tránh mất dữ liệu giỏ hàng của khách.
- **Implementation:** Cần mã nguồn cấu hình cụ thể để có thể áp dụng ngay, không chỉ dừng ở lý thuyết.

Prompt đa chiều kết hợp các kỹ thuật What-if Scenario, Multiple Options và yêu cầu Implementation giúp AI tạo ra phản hồi toàn diện, có tính ứng dụng cao.

---

## 2. Prompt tối ưu (đầy đủ 5 thành phần)

```
Prompt gửi cho AI:

[VAI TRÒ - Role]
Bạn là một Kiến trúc sư hệ thống (System Architect) cấp Senior với hơn 10 năm kinh nghiệm thiết kế hệ thống thương mại điện tử quy mô lớn, đặc biệt am hiểu về caching, database optimization và high-availability architecture.

[BỐI CẢNH - Context]
Hệ thống SpeedyCart là nền tảng thương mại điện tử đang phục vụ hàng trăm nghìn người dùng đồng thời. Giỏ hàng tạm thời (Shopping Cart) hiện tại lưu trữ hoàn toàn trên SQL Database (MySQL), gây ra các vấn đề:
- Tần suất đọc/ghi rất cao khi người dùng thêm, xóa, thay đổi số lượng sản phẩm.
- Độ trễ trang web tăng đáng kể trong giờ cao điểm.
- Hệ thống có nguy cơ nghẽn cổ chai (bottleneck) ở tầng database.
Công nghệ hiện tại: Java Spring Boot, MySQL, triển khai trên cloud.

[NHIỆM VỤ - Task]
Hãy thực hiện các phân tích sau:

1. **Multiple Options:** Đề xuất ít nhất 3 phương án công nghệ lưu trữ dữ liệu giỏ hàng tạm thời. Các phương án nên bao gồm: SQL Database (hiện tại), In-memory Redis Cache, và Client-side Session/Cookie. Có thể bổ sung thêm phương án khác nếu phù hợp.

2. **Trade-offs:** Lập bảng so sánh chi tiết giữa các phương án theo các tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu (Data Consistency), Khả năng chịu lỗi/mất mát dữ liệu (Fault Tolerance), và Độ phức tạp triển khai (Implementation Complexity).

3. **What-if Scenario:** Phân tích kịch bản giả định: "Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện? Làm thế nào để đảm bảo giỏ hàng của khách hàng không bị biến mất hoàn toàn?" Đề xuất cơ chế Persistence (RDB/AOF) của Redis kết hợp cơ chế fallback ghi tạm xuống SQL.

4. **Implementation:** Cung cấp đoạn mã cấu hình kết nối Redis (RedisTemplate) bằng Java Spring Boot đảm bảo an toàn, có xử lý connection pool và serialization phù hợp.

[ĐỊNH DẠNG - Format]
- Phần 1: Liệt kê các phương án dưới dạng danh sách có đánh số, mỗi phương án mô tả ngắn gọn 2-3 câu.
- Phần 2: Trình bày bảng so sánh dạng bảng Markdown với các cột rõ ràng.
- Phần 3: Viết phân tích kịch bản dạng đoạn văn kỹ thuật, kèm sơ đồ luồng fallback nếu có thể.
- Phần 4: Mã Java Spring Boot hoàn chỉnh trong code block, có comment giải thích.

[RÀNG BUỘC - Constraints]
- Sử dụng Java Spring Boot làm nền tảng chính.
- Mã nguồn phải production-ready, có xử lý exception và connection pooling.
- Phân tích phải khách quan, nêu rõ ưu và nhược điểm của từng phương án.
- Kịch bản What-if phải đưa ra giải pháp cụ thể, không chỉ nêu vấn đề.
```

---

## 3. Minh chứng chạy thực tế (AI Response Log)

> **Công cụ AI sử dụng:** ChatGPT / Gemini / Claude  
> **Thời gian chạy:** [Điền ngày giờ chạy]

### Prompt đã gửi:

```
Bạn là một Kiến trúc sư hệ thống (System Architect) cấp Senior với hơn 10 năm kinh nghiệm thiết kế hệ thống thương mại điện tử quy mô lớn, đặc biệt am hiểu về caching, database optimization và high-availability architecture.

Hệ thống SpeedyCart là nền tảng thương mại điện tử đang phục vụ hàng trăm nghìn người dùng đồng thời. Giỏ hàng tạm thời (Shopping Cart) hiện tại lưu trữ hoàn toàn trên SQL Database (MySQL), gây ra các vấn đề:
- Tần suất đọc/ghi rất cao khi người dùng thêm, xóa, thay đổi số lượng sản phẩm.
- Độ trễ trang web tăng đáng kể trong giờ cao điểm.
- Hệ thống có nguy cơ nghẽn cổ chai (bottleneck) ở tầng database.
Công nghệ hiện tại: Java Spring Boot, MySQL, triển khai trên cloud.

Hãy thực hiện các phân tích sau:

1. Multiple Options: Đề xuất ít nhất 3 phương án công nghệ lưu trữ dữ liệu giỏ hàng tạm thời (bao gồm SQL Database, In-memory Redis Cache, Client-side Session/Cookie, và có thể bổ sung thêm).

2. Trade-offs: Lập bảng so sánh chi tiết giữa các phương án theo tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/mất mát dữ liệu, Độ phức tạp triển khai.

3. What-if Scenario: Phân tích kịch bản: "Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện? Làm thế nào để đảm bảo giỏ hàng của khách hàng không bị biến mất hoàn toàn?" Đề xuất cơ chế Persistence RDB/AOF của Redis kết hợp fallback ghi tạm xuống SQL.

4. Implementation: Cung cấp đoạn mã cấu hình kết nối Redis (RedisTemplate) bằng Java Spring Boot an toàn, có connection pool và serialization.

Trình bày bảng so sánh dạng Markdown table. Mã Java phải production-ready với exception handling.
```

### Phản hồi của AI:

```
## 1. Các phương án công nghệ lưu trữ giỏ hàng tạm thời

### Phương án 1: SQL Database (MySQL) — Phương án hiện tại
Giỏ hàng được lưu trực tiếp vào bảng trong MySQL. Mỗi thao tác thêm/xóa/sửa sản phẩm 
đều thực hiện INSERT/UPDATE/DELETE lên database. Đây là cách tiếp cận truyền thống, đảm bảo 
tính nhất quán dữ liệu (ACID) nhưng gây nghẽn cổ chai khi tần suất đọc/ghi cao.

### Phương án 2: In-memory Redis Cache
Giỏ hàng được lưu trữ trên Redis — một hệ thống key-value store hoạt động hoàn toàn trên 
bộ nhớ RAM. Tốc độ đọc/ghi cực nhanh (sub-millisecond latency). Redis hỗ trợ các cấu trúc 
dữ liệu phong phú (Hash, List, Set) phù hợp để biểu diễn giỏ hàng. Tuy nhiên, dữ liệu có 
nguy cơ mất khi server crash nếu không cấu hình persistence.

### Phương án 3: Client-side Session/Cookie
Giỏ hàng được lưu trữ phía client (trình duyệt) dưới dạng cookie hoặc localStorage/sessionStorage. 
Không tạo tải lên server, nhưng bị giới hạn dung lượng (~4KB với cookie), không đồng bộ 
giữa các thiết bị, và có rủi ro bảo mật (dữ liệu có thể bị chỉnh sửa phía client).

### Phương án 4: Hybrid — Redis Primary + MySQL Fallback (Đề xuất thêm)
Kết hợp Redis làm tầng lưu trữ chính cho giỏ hàng (đọc/ghi nhanh) và MySQL làm tầng 
backup/fallback. Dữ liệu giỏ hàng được đồng bộ định kỳ hoặc bất đồng bộ từ Redis xuống 
MySQL. Khi Redis gặp sự cố, hệ thống tự động chuyển sang đọc/ghi trên MySQL.

---

## 2. Bảng so sánh chi tiết (Trade-offs)

| Tiêu chí | SQL Database (MySQL) | In-memory Redis Cache | Client-side Session/Cookie | Hybrid (Redis + MySQL) |
|---|---|---|---|---|
| **Tốc độ đọc/ghi** | Chậm (5-20ms/query, phụ thuộc index và load) | Rất nhanh (<1ms, hoạt động trên RAM) | Nhanh phía client (0ms server load), nhưng chậm khi cần đồng bộ | Nhanh (đọc/ghi Redis <1ms, sync xuống MySQL bất đồng bộ) |
| **Tính đồng nhất dữ liệu (Consistency)** | Cao — đảm bảo ACID transaction | Trung bình — eventual consistency, không hỗ trợ full ACID | Thấp — không đồng bộ giữa các thiết bị, dễ bị desync | Cao — Redis phục vụ real-time, MySQL đảm bảo durability |
| **Khả năng chịu lỗi / mất mát dữ liệu** | Cao — dữ liệu persist trên disk, có backup/replication | Trung bình — mất dữ liệu khi crash nếu không bật RDB/AOF | Thấp — mất khi xóa cookie/cache trình duyệt | Cao — Redis crash vẫn còn bản sao trên MySQL |
| **Độ phức tạp triển khai** | Thấp — sử dụng infrastructure sẵn có | Trung bình — cần setup Redis cluster, quản lý TTL, serialization | Thấp — chỉ cần code phía frontend | Cao — cần thiết kế cơ chế sync, fallback, health check |
| **Khả năng mở rộng (Scalability)** | Giới hạn — vertical scaling, bottleneck ở DB | Cao — horizontal scaling với Redis Cluster | Không áp dụng (phía client) | Rất cao — tách biệt read/write layer |
| **Bảo mật** | Cao — dữ liệu nằm trên server | Cao — dữ liệu nằm trên server | Thấp — dữ liệu phía client, có thể bị tamper | Cao — dữ liệu nằm trên server |

**Khuyến nghị:** Phương án **Hybrid (Redis + MySQL Fallback)** là tối ưu nhất cho SpeedyCart vì kết hợp được tốc độ của Redis với tính bền vững của MySQL, đồng thời có cơ chế dự phòng khi sự cố xảy ra.

---

## 3. Phân tích What-if Scenario: Redis Crash

### Kịch bản: Cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện

**Hậu quả nếu không có biện pháp dự phòng:**
- Toàn bộ dữ liệu giỏ hàng tạm thời trên RAM bị mất hoàn toàn.
- Khách hàng mất giỏ hàng đang chọn, phải thêm lại sản phẩm từ đầu.
- Trải nghiệm người dùng bị ảnh hưởng nghiêm trọng, có thể dẫn đến mất doanh thu.

### Giải pháp: Cơ chế Persistence kết hợp Fallback

#### A. Cấu hình Redis Persistence (RDB + AOF)

**RDB (Redis Database Backup):**
- Redis tạo snapshot toàn bộ dataset tại các thời điểm định kỳ (ví dụ: mỗi 60 giây nếu có ≥1000 key thay đổi).
- File dump.rdb được lưu trên disk, dùng để khôi phục khi Redis restart.
- Ưu điểm: File compact, khôi phục nhanh.
- Nhược điểm: Có thể mất dữ liệu trong khoảng thời gian giữa 2 lần snapshot.

Cấu hình trong `redis.conf`:
```
save 900 1        # Snapshot sau 900 giây nếu ≥1 key thay đổi
save 300 10       # Snapshot sau 300 giây nếu ≥10 key thay đổi
save 60 10000     # Snapshot sau 60 giây nếu ≥10000 key thay đổi
rdbcompression yes
dbfilename dump.rdb
dir /var/lib/redis
```

**AOF (Append Only File):**
- Redis ghi lại mọi thao tác ghi vào file AOF theo thời gian thực.
- Khi restart, Redis replay lại file AOF để khôi phục dữ liệu.
- Có 3 chế độ fsync: `always` (an toàn nhất, chậm nhất), `everysec` (cân bằng), `no` (nhanh nhất, rủi ro nhất).

Cấu hình trong `redis.conf`:
```
appendonly yes
appendfilename "appendonly.aof"
appendfsync everysec    # Đồng bộ mỗi giây — cân bằng giữa hiệu năng và an toàn
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

**Khuyến nghị:** Bật cả RDB và AOF đồng thời. RDB cho phép khôi phục nhanh khi toàn bộ 
dataset cần restore, còn AOF đảm bảo mất tối đa chỉ ~1 giây dữ liệu.

#### B. Cơ chế Fallback ghi tạm xuống MySQL

Khi Redis không khả dụng (health check thất bại), hệ thống tự động chuyển sang ghi 
giỏ hàng trực tiếp vào MySQL:

**Luồng xử lý Fallback:**

1. Application gửi request đọc/ghi giỏ hàng đến Redis.
2. Nếu Redis phản hồi bình thường → xử lý như thường.
3. Nếu Redis timeout hoặc connection refused → kích hoạt fallback:
   - Ghi dữ liệu giỏ hàng vào bảng `cart_fallback` trong MySQL.
   - Đánh dấu flag `is_fallback = true` để biết dữ liệu cần sync lại.
4. Khi Redis khôi phục (health check thành công):
   - Background job đọc các bản ghi `is_fallback = true` từ MySQL.
   - Đồng bộ ngược lại Redis.
   - Xóa hoặc đánh dấu đã sync trong MySQL.

```
[Client Request]
       |
       v
[CartService] ---> [Redis Available?]
       |                  |
      YES                 NO
       |                  |
       v                  v
  [Read/Write       [Read/Write
   from Redis]       from MySQL
       |            (cart_fallback)]
       |                  |
       v                  v
  [Return Response]  [Return Response]
                          |
                     [When Redis recovers]
                          |
                          v
                   [Sync MySQL → Redis]
                   [Clear fallback flag]
```

---

## 4. Mã nguồn cấu hình RedisTemplate — Java Spring Boot

### 4.1. Dependencies (pom.xml)

```xml
<dependencies>
    <!-- Spring Boot Starter Data Redis -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>

    <!-- Lettuce Connection Pool (mặc định trong Spring Boot) -->
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-pool2</artifactId>
    </dependency>

    <!-- Jackson for JSON Serialization -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
    </dependency>
</dependencies>
```

### 4.2. Cấu hình application.yml

```yaml
spring:
  redis:
    host: localhost
    port: 6379
    password: ${REDIS_PASSWORD:}
    timeout: 3000ms
    lettuce:
      pool:
        max-active: 20        # Số connection tối đa trong pool
        max-idle: 10           # Số connection idle tối đa
        min-idle: 5            # Số connection idle tối thiểu
        max-wait: 2000ms       # Thời gian chờ tối đa khi pool hết connection
      shutdown-timeout: 200ms
```

### 4.3. RedisConfig.java — Cấu hình RedisTemplate

```java
package com.speedycart.config;

import com.fasterxml.jackson.annotation.JsonAutoDetect;
import com.fasterxml.jackson.annotation.PropertyAccessor;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.jsontype.impl.LaissezFaireSubTypeValidator;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // Key serializer: dùng String để dễ debug và quản lý
        StringRedisSerializer stringSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);

        // Value serializer: dùng JSON để đọc được và tương thích cross-platform
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        objectMapper.activateDefaultTyping(
                LaissezFaireSubTypeValidator.instance,
                ObjectMapper.DefaultTyping.NON_FINAL
        );

        GenericJackson2JsonRedisSerializer jsonSerializer =
                new GenericJackson2JsonRedisSerializer(objectMapper);
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        template.afterPropertiesSet();
        return template;
    }
}
```

### 4.4. CartService.java — Service xử lý giỏ hàng với Fallback

```java
package com.speedycart.service;

import com.speedycart.model.CartItem;
import com.speedycart.repository.CartFallbackRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;
import java.util.concurrent.TimeUnit;
import java.util.stream.Collectors;

@Service
public class CartService {

    private static final Logger log = LoggerFactory.getLogger(CartService.class);
    private static final String CART_KEY_PREFIX = "cart:user:";
    private static final long CART_TTL_HOURS = 72; // Giỏ hàng hết hạn sau 72 giờ

    private final RedisTemplate<String, Object> redisTemplate;
    private final CartFallbackRepository fallbackRepository;

    public CartService(RedisTemplate<String, Object> redisTemplate,
                       CartFallbackRepository fallbackRepository) {
        this.redisTemplate = redisTemplate;
        this.fallbackRepository = fallbackRepository;
    }

    // Thêm sản phẩm vào giỏ hàng
    public void addToCart(String userId, CartItem item) {
        String key = CART_KEY_PREFIX + userId;
        try {
            redisTemplate.opsForHash().put(key, item.getProductId(), item);
            redisTemplate.expire(key, CART_TTL_HOURS, TimeUnit.HOURS);
            log.info("Added item {} to cart for user {} via Redis", item.getProductId(), userId);
        } catch (Exception e) {
            log.warn("Redis unavailable, falling back to MySQL for user {}: {}", userId, e.getMessage());
            fallbackRepository.saveCartItem(userId, item);
        }
    }

    // Lấy toàn bộ giỏ hàng
    public List<CartItem> getCart(String userId) {
        String key = CART_KEY_PREFIX + userId;
        try {
            Map<Object, Object> entries = redisTemplate.opsForHash().entries(key);
            if (!entries.isEmpty()) {
                return entries.values().stream()
                        .map(v -> (CartItem) v)
                        .collect(Collectors.toList());
            }
        } catch (Exception e) {
            log.warn("Redis unavailable, reading cart from MySQL for user {}: {}", userId, e.getMessage());
        }
        return fallbackRepository.getCartItems(userId);
    }

    // Xóa sản phẩm khỏi giỏ hàng
    public void removeFromCart(String userId, String productId) {
        String key = CART_KEY_PREFIX + userId;
        try {
            redisTemplate.opsForHash().delete(key, productId);
            log.info("Removed item {} from cart for user {} via Redis", productId, userId);
        } catch (Exception e) {
            log.warn("Redis unavailable, removing from MySQL for user {}: {}", userId, e.getMessage());
            fallbackRepository.removeCartItem(userId, productId);
        }
    }

    // Xóa toàn bộ giỏ hàng
    public void clearCart(String userId) {
        String key = CART_KEY_PREFIX + userId;
        try {
            redisTemplate.delete(key);
        } catch (Exception e) {
            log.warn("Redis unavailable, clearing cart from MySQL for user {}: {}", userId, e.getMessage());
            fallbackRepository.clearCart(userId);
        }
    }
}
```
```

---

**Lưu ý:** Sinh viên cần tự chạy prompt trên công cụ AI (ChatGPT, Gemini, Claude...), sau đó thay thế phần "Phản hồi của AI" bằng kết quả thực tế nhận được. Nội dung trên là mẫu tham khảo cấu trúc bài làm.
