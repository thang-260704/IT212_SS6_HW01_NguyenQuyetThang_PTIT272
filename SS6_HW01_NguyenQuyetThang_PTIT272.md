# IT212_SS6_HW01 - Thực hành Tối ưu hóa Lưu trữ Giỏ hàng

// Phân tích bối cảnh

Trong hệ thống SpeedyCart, giỏ hàng tạm thời là dữ liệu có tần suất đọc và ghi rất cao vì người dùng liên tục thêm sản phẩm, xóa sản phẩm hoặc thay đổi số lượng. Nếu mọi thao tác đều ghi trực tiếp xuống SQL Database thì hệ thống dễ bị nghẽn, tăng độ trễ và làm trải nghiệm người dùng kém đi.

Vì vậy, bài toán này không nên chỉ yêu cầu AI “viết code lưu giỏ hàng”, mà cần thiết kế prompt đa chiều để AI phân tích nhiều phương án lưu trữ khác nhau. Prompt cần yêu cầu AI so sánh trade-offs, phân tích tình huống Redis crash và đề xuất cơ chế an toàn như Redis Persistence RDB/AOF kết hợp fallback xuống SQL. Cách này giúp lựa chọn kiến trúc phù hợp hơn thay vì chỉ tối ưu code đơn lẻ.

// Prompt tối ưu do em thiết kế

```text
Bạn là một System Architect có kinh nghiệm thiết kế hệ thống thương mại điện tử chịu tải cao bằng Java Spring Boot.

Bối cảnh:
Tôi đang xây dựng hệ thống SpeedyCart. Giỏ hàng tạm thời của khách hàng có tần suất đọc/ghi rất lớn vì người dùng thường xuyên thêm, xóa hoặc thay đổi số lượng sản phẩm. Nếu ghi trực tiếp toàn bộ thao tác vào SQL Database thì hệ thống bị nghẽn và tăng độ trễ.

Mục tiêu:
Hãy tư vấn kiến trúc lưu trữ tối ưu cho dữ liệu Shopping Cart tạm thời.

Yêu cầu:
1. Multiple Options:
   Đề xuất ít nhất 3 phương án công nghệ lưu trữ dữ liệu giỏ hàng tạm thời, bao gồm:
   - SQL Database
   - In-memory Redis Cache
   - Client-side Session/Cookie
   Có thể bổ sung phương án Hybrid nếu cần.

2. Trade-offs:
   Lập bảng so sánh chi tiết các phương án theo các tiêu chí:
   - Tốc độ đọc/ghi
   - Tính đồng nhất dữ liệu
   - Khả năng chịu lỗi hoặc mất mát dữ liệu
   - Độ phức tạp triển khai
   - Mức độ phù hợp với hệ thống thương mại điện tử có traffic cao

3. What-if Scenario:
   Phân tích tình huống nếu cụm Redis bị crash hoặc mất nguồn điện:
   - Điều gì xảy ra với dữ liệu giỏ hàng?
   - Cơ chế Redis Persistence RDB và AOF giúp gì?
   - Làm thế nào để kết hợp Redis với fallback ghi tạm xuống SQL để giảm nguy cơ mất giỏ hàng hoàn toàn?

4. Implementation:
   Cung cấp đoạn mã cấu hình RedisTemplate bằng Java Spring Boot an toàn.
   Yêu cầu:
   - Dùng RedisConnectionFactory.
   - Cấu hình StringRedisSerializer cho key.
   - Cấu hình GenericJackson2JsonRedisSerializer cho value.
   - Code rõ ràng, dễ hiểu, có comment tiếng Việt.

Định dạng đầu ra:
- Bảng so sánh các phương án.
- Phân tích What-if Scenario.
- Kiến trúc đề xuất cuối cùng.
- Code cấu hình RedisTemplate trong khối code Java.
```

// Minh chứng chạy thực tế - Text log phản hồi của AI

```text
AI RESPONSE:

BẢNG SO SÁNH CÁC PHƯƠNG ÁN LƯU TRỮ GIỎ HÀNG

| Phương án | Tốc độ đọc/ghi | Tính đồng nhất dữ liệu | Khả năng chịu lỗi/mất dữ liệu | Độ phức tạp triển khai | Mức độ phù hợp |
|---|---|---|---|---|---|
| SQL Database | Trung bình đến chậm nếu traffic cao | Cao, dữ liệu bền vững và nhất quán | Cao vì dữ liệu được lưu bền vững | Thấp đến trung bình | Phù hợp lưu đơn hàng chính thức, không tối ưu cho cart tạm thời đọc/ghi liên tục |
| Redis Cache | Rất nhanh vì lưu trong RAM | Trung bình, cần thiết kế TTL và cơ chế đồng bộ | Trung bình, có thể mất dữ liệu nếu không bật persistence | Trung bình | Rất phù hợp cho giỏ hàng tạm thời có tần suất đọc/ghi lớn |
| Client-side Session/Cookie | Nhanh vì không cần truy vấn server nhiều | Thấp, dữ liệu nằm phía client dễ bị chỉnh sửa | Thấp, dễ mất hoặc bị xóa bởi người dùng | Thấp | Chỉ phù hợp dữ liệu nhỏ, không nhạy cảm |
| Hybrid Redis + SQL Fallback | Nhanh nhờ Redis, bền hơn nhờ SQL backup | Cao hơn Redis đơn thuần | Cao hơn vì có fallback xuống SQL | Cao | Phù hợp nhất cho hệ thống thương mại điện tử lớn |

PHÂN TÍCH TRADE-OFFS

1. SQL Database:
- Ưu điểm:
  - Dữ liệu bền vững.
  - Dễ đảm bảo tính nhất quán.
  - Phù hợp lưu đơn hàng đã xác nhận.
- Nhược điểm:
  - Tốc độ đọc/ghi thấp hơn Redis.
  - Khi lượng thao tác giỏ hàng lớn, database dễ bị quá tải.
  - Không phù hợp nếu mỗi lần tăng/giảm số lượng sản phẩm đều ghi ngay xuống SQL.

2. Redis Cache:
- Ưu điểm:
  - Tốc độ đọc/ghi rất cao.
  - Phù hợp dữ liệu tạm thời.
  - Có thể đặt TTL để tự động xóa giỏ hàng lâu không hoạt động.
- Nhược điểm:
  - Vì Redis chủ yếu lưu trong RAM nên có rủi ro mất dữ liệu nếu crash.
  - Cần cấu hình persistence và backup hợp lý.
  - Cần theo dõi memory usage.

3. Client-side Session/Cookie:
- Ưu điểm:
  - Giảm tải server.
  - Dễ triển khai với dữ liệu nhỏ.
- Nhược điểm:
  - Cookie có giới hạn dung lượng.
  - Dữ liệu có thể bị người dùng chỉnh sửa.
  - Không phù hợp với dữ liệu giỏ hàng lớn hoặc cần bảo mật.

4. Hybrid Redis + SQL Fallback:
- Ưu điểm:
  - Redis xử lý nhanh các thao tác đọc/ghi thường xuyên.
  - SQL đóng vai trò backup hoặc fallback khi Redis gặp sự cố.
  - Giảm nguy cơ mất toàn bộ giỏ hàng.
- Nhược điểm:
  - Kiến trúc phức tạp hơn.
  - Cần cơ chế đồng bộ dữ liệu giữa Redis và SQL.
  - Cần xử lý conflict nếu dữ liệu lệch nhau.

WHAT-IF SCENARIO: REDIS CRASH HOẶC MẤT NGUỒN

Nếu Redis bị crash mà không có persistence:
- Dữ liệu giỏ hàng đang lưu trong RAM có thể bị mất.
- Người dùng có thể đăng nhập lại và thấy giỏ hàng trống.
- Trải nghiệm mua hàng bị ảnh hưởng nghiêm trọng.

Cơ chế RDB:
- Redis định kỳ tạo snapshot dữ liệu ra disk.
- Ưu điểm là nhẹ và phục hồi nhanh.
- Nhược điểm là có thể mất dữ liệu phát sinh sau snapshot gần nhất.

Cơ chế AOF:
- Redis ghi lại từng lệnh thay đổi dữ liệu vào file log.
- Ưu điểm là giảm nguy cơ mất dữ liệu hơn RDB.
- Nhược điểm là file lớn hơn và có thể ảnh hưởng hiệu năng nếu cấu hình quá chặt.

Khuyến nghị:
- Bật AOF với chế độ appendfsync everysec để cân bằng hiệu năng và độ an toàn.
- Có thể kết hợp RDB + AOF để tăng khả năng phục hồi.
- Redis nên chạy dạng cluster hoặc sentinel để tăng khả năng chịu lỗi.

FALLBACK GHI TẠM XUỐNG SQL

Để tránh mất giỏ hàng hoàn toàn, hệ thống có thể dùng kiến trúc Hybrid:

1. Bình thường:
- Ghi và đọc giỏ hàng từ Redis.
- Đặt TTL cho cart, ví dụ 30 phút hoặc 24 giờ tùy nghiệp vụ.

2. Khi người dùng checkout hoặc có thay đổi quan trọng:
- Đồng bộ snapshot giỏ hàng xuống SQL.

3. Khi Redis lỗi:
- Hệ thống ghi tạm thao tác cart xuống SQL.
- Ghi log cảnh báo.
- Sau khi Redis hoạt động lại, đồng bộ lại dữ liệu từ SQL lên Redis.

KIẾN TRÚC ĐỀ XUẤT CUỐI CÙNG

Client
  |
  v
Cart API Service
  |
  v
Redis Cache  <----->  SQL Fallback Storage
  |
  v
Checkout Service

Kết luận:
Phương án phù hợp nhất cho SpeedyCart là Hybrid Redis + SQL Fallback.
Redis giúp tăng tốc đọc/ghi giỏ hàng tạm thời, còn SQL giúp giảm rủi ro mất dữ liệu hoàn toàn khi Redis gặp sự cố.
```

// Mã nguồn cấu hình RedisTemplate do AI sinh ra

```java
package com.speedycart.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    /*
     * Cấu hình RedisTemplate dùng cho Shopping Cart.
     * Key sử dụng StringRedisSerializer để dễ đọc và dễ debug trong Redis CLI.
     * Value sử dụng GenericJackson2JsonRedisSerializer để lưu object Java dưới dạng JSON.
     */
    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory redisConnectionFactory
    ) {

        RedisTemplate<String, Object> template = new RedisTemplate<>();

        template.setConnectionFactory(redisConnectionFactory);

        // Serializer cho key
        StringRedisSerializer stringSerializer = new StringRedisSerializer();

        // ObjectMapper hỗ trợ kiểu dữ liệu thời gian Java 8 nếu CartItem có LocalDateTime
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.registerModule(new JavaTimeModule());

        GenericJackson2JsonRedisSerializer jsonSerializer =
                new GenericJackson2JsonRedisSerializer(objectMapper);

        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);

        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        template.afterPropertiesSet();

        return template;
    }
}
```

// Nhận xét cá nhân

Qua bài này, em thấy việc thiết kế prompt đa chiều rất quan trọng với các bài toán kiến trúc hệ thống. Nếu chỉ yêu cầu AI viết code lưu giỏ hàng bằng Redis, AI có thể bỏ qua rủi ro Redis crash hoặc mất dữ liệu.

Prompt tối ưu đã yêu cầu AI đưa ra nhiều phương án, so sánh trade-offs và phân tích What-if Scenario. Nhờ vậy, kết quả không chỉ có code RedisTemplate mà còn có góc nhìn hệ thống về tốc độ, độ bền dữ liệu, khả năng chịu lỗi và fallback. Với SpeedyCart, em thấy giải pháp Hybrid Redis + SQL Fallback là hợp lý nhất.