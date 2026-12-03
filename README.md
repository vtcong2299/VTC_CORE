# VTC Core

Cài một lần toàn bộ package VTC. Package này không chứa code dùng trong game, chỉ khai báo danh sách
package dưới đây và tự cài chúng.

## Trước khi cài

Import vào project trước (Asset Store):

1. **DOTween**, rồi chạy **Tools > Demigiant > DOTween Utility Panel > Setup DOTween**. VTC UI cần DOTween
   để biên dịch.
2. **Odin Inspector** (không bắt buộc, dùng cho Inspector của VTC UI).

## Cài đặt

Unity > **Window > Package Manager > + > Add package from git URL**:

```
https://github.com/vtcong2299/VTC_CORE.git
```

Khoảng vài giây sau khi Unity biên dịch xong, các package dưới đây được tự cài cùng một lần, Unity chỉ
biên dịch lại một lần. Console ghi `[VTC Packages] Đã cài package phụ thuộc.` khi xong.

| Thứ tự | Package | Phụ thuộc |
|---|---|---|
| 1 | [VTC Singleton](https://github.com/vtcong2299/VTC_Singleton) | |
| 2 | [VTC Extensions](https://github.com/vtcong2299/VTC_Extensions) | |
| 3 | [VTC Event](https://github.com/vtcong2299/VTC_Event) | |
| 4 | [VTC Custom Behaviour](https://github.com/vtcong2299/VTC_CustomBehavior) | Singleton |
| 5 | [VTC Fast Pool](https://github.com/vtcong2299/VTC_FastPool) | |
| 6 | [VTC Fast Save](https://github.com/vtcong2299/VTC_FastSaveData) | |
| 7 | [VTC FSM](https://github.com/vtcong2299/VTC_FSM) | |
| 8 | [VTC Weighted Randomizer](https://github.com/vtcong2299/VTC_WeightedRandomizer) | |
| 9 | [VTC UI](https://github.com/vtcong2299/VTC_UI) | Singleton, Extensions, Event, DOTween |

Package nào đã có trong project (cài qua git URL hoặc chép vào `Assets/`) thì được bỏ qua.
Gỡ VTC Core không gỡ các package đã cài.

Muốn cài từng package thay vì cả bộ thì cài theo đúng thứ tự trong bảng.

## Cập nhật

Mỗi lần mở Unity Editor, các package `com.vtcong.*` đang cài qua git URL được kiểm tra bản mới. Có bản
mới hơn trên GitHub thì hiện hộp thoại: **Cập nhật**, **Để sau** hoặc **Bỏ qua bản này**.
Cài bằng git URL **không gắn tag** để nút Update của Package Manager lấy được bản mới.

## Nâng từ VTC Core 1.x

VTC Core 1.x (repo `VTC_Core-Naba-`) chứa code dùng chung và cùng tên package `com.vtcong.core`. Cài
bản này vào project đang dùng 1.x sẽ thay thế bản 1.x, code dùng class của 1.x có thể không biên dịch được.
