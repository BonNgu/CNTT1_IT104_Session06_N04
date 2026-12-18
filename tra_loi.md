# Trả lời N4

## Tệp phông được tải

Đo trong Chromium với Network → Font và `Disable cache`. Google có thể cập nhật các tệp này theo thời gian.

| Trang | Số tệp phông đã tải | Tên tệp |
|---|---:|---|
| `index.html` | 5 | Lexend: `wlpwgwvFAVdoq2_v9KQU4Wc.woff2`, `wlpwgwvFAVdoq2_v9aQU4Wc.woff2`, `wlpwgwvFAVdoq2_v-6QU.woff2`; Literata: `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2`, `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2` |
| `dat-lich.html` | 6 | Lexend: `wlpwgwvFAVdoq2_v9KQU4Wc.woff2`, `wlpwgwvFAVdoq2_v9aQU4Wc.woff2`, `wlpwgwvFAVdoq2_v-6QU.woff2`; Literata: `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2`, `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2`, `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J__WTFCW.woff2` |

## Rendered Fonts

Đã kiểm tra trong DevTools → Computed → Rendered Fonts:

| Phần tử | Phông đo được |
|---|---|
| `h1` của `index.html` | Literata |
| `h1` của `dat-lich.html` | Literata |
| Liên kết “Đặt lịch đo” | Lexend |
| Ô tiêu đề “Kiểu áo” | Lexend |
| Nhãn “Họ tên” | Lexend |
| Ô nhập “Họ tên” | Arial |

Ô nhập không kế thừa phông từ `body`; trình duyệt dùng Arial mặc định cho điều khiển biểu mẫu, nên phông của nó khác nhãn “Họ tên”.
