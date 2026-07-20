# VNPT Geo Insights — Heatmap độ phủ kênh

Demo React hiển thị độ phủ điểm kênh theo bốn cấp: **toàn quốc → tỉnh/thành phố → khu vực VNPT → xã/phường**.

## Chạy dự án

```bash
npm install
npm run prepare:data
npm run dev
```

Kiểm tra trước khi bàn giao:

```bash
npm run lint
npm run build
```

## Kiến trúc dữ liệu demo

- `public/data/provinces.geojson`: ranh giới và chỉ số tổng hợp của 34 tỉnh/thành phố.
- `public/data/communes/{provinceCode}.geojson`: ranh giới xã theo từng tỉnh, có `regionCode`.
- `public/data/regions.mock.json`: mapping khu vực VNPT với danh sách mã xã. Đây là dữ liệu mock sẽ được thay bằng API đối tác.
- `public/data/transaction-points.json`: điểm kênh có tọa độ, phạm vi hành chính và trạng thái.
- `public/data/sovereignty-islands.geojson`: lớp chủ quyền Hoàng Sa, Trường Sa hiển thị độc lập trên basemap.
- `public/map-styles/vnpt-light.json`: style OpenFreeMap chỉ ưu tiên nhãn tiếng Việt/Latin và không hiển thị lớp ranh giới tranh chấp của nhà cung cấp.

Thang độ phủ: xanh lá `>= 100%`, vàng `80–<100%`, cam `50–<80%`, đỏ `<50%`, xám khi chưa có điểm.

## Bản đồ nền

Demo dùng OpenFreeMap public tiles, không cần API key. Nếu dịch vụ nền lỗi, GeoJSON và các thao tác lọc vẫn hoạt động trên nền trung tính. Với môi trường production cần đánh giá lại lưu lượng, chính sách sử dụng và SLA của nhà cung cấp; phần tích hợp được tách tại `src/components/OpenFreeMapLayer.jsx` để có thể thay endpoint/style mà không đổi logic nghiệp vụ.
