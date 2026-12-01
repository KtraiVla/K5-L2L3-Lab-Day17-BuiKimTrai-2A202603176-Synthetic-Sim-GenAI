# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh đường phố ban đêm có đèn đường chiếu sáng (bên trái là tòa nhà nhiều tầng màu cam-nâu, bên phải là nhà dân thấp tầng); mặt đường có độ bóng ẩm nhẹ phản chiếu ánh đèn nhưng hầu như không thấy hạt mưa rơi rõ dù kịch bản đặt mưa 42. Trên ảnh chỉ thấy 1 xe buýt (`bus #1`) nằm chắn ngang hai làn đường (đầu hướng sang phải) và 1 người đi bộ (`person #3`) bước ở phía trước thân xe buýt, lộ hoàn toàn. So với S-01: đúng thế xe buýt chắn ngang và người đi bộ phía trước, nhưng không thấy xe con phía trước, không có người khuất sau xe buýt và mật độ xe/người quá vắng so với mức tối đa 40 xe, 20 người.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám rất sát thân xe, bánh xe, gương chiếu hậu bên phải và dáng người. Không có vật thể nào nhìn thấy trên ảnh bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng tham số mưa từ `42` lên `75–85` (hoặc tăng cường hiển thị hạt mưa rơi), bổ sung ít nhất 1–2 xe con trong góc nhìn camera và đặt thêm người đi bộ bước từ phía sau xe buýt ra thay vì để người đi bộ lộ rõ hoàn toàn phía trước.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cảnh đường tối sát vỉa hè trái và tường đá xám bên phải, phía trên cột đèn có quầng sương mờ nhẹ (`sương 12`), mặt đường bóng ẩm phản chiếu ánh đèn nhưng không thấy hạt mưa rơi. Vị trí xe buýt (`bus #1`) đặt không hợp lý: thân xe nằm lấn lên vỉa hè bên trái và phần đuôi xe bị thân cùng tán cây xuyên thẳng qua (lỗi va chạm vật thể rất rõ). Trên ảnh chỉ có 1 xe buýt và 1 người đi bộ (`person #3`) bước ở phía trước gần đầu xe, mặt hướng sang phải, không bị che khuất. So với S-01: sai thực tế ở lỗi xe buýt đè vỉa hè/xuyên cây và thiếu hoàn toàn xe con hay người đi bộ khác trong khung hình.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.94`) tách trừ đúng phần thân và tán cây che phía trước đuôi xe, nhưng bounding box trùm qua cả khe bị tán cây che nên hơi phồng ở góc trên trái; `person #3` (`vis=1.00`) có box và mask bám sát cơ thể. Không thấy vật thể nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm và giới hạn tọa độ đặt xe buýt nằm gọn trong lòng đường để không trèo vỉa hè hay xuyên cây; tăng mật độ mưa lên `75+` và bố trí thêm xe con, người đi bộ xuất hiện trong tầm nhìn camera.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư giao lộ rộng ban đêm có đèn đường hai bên và đèn tín hiệu đỏ phía sau đầu xe buýt; mặt đường có vệt bóng ẩm phản xạ ánh đèn nhưng không thấy rõ hạt mưa rơi. Xe buýt (`bus #1`) nằm chắn ngang giữa giao lộ (vạch vàng đôi cắt ngang dưới gầm sau), người đi bộ (`person #3`) bước ở phía trước gần phần giữa-sau thân xe, mặt hướng sang trái và lộ hoàn toàn. So với S-01: đúng vị trí xe buýt và người băng qua phía trước, nhưng cả ngã tư rộng chỉ có 1 xe buýt và 1 người, thiếu hẳn xe con phía trước và xe chạy tự do.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm rất sát từng chi tiết kể cả gương chiếu hậu bên phải và bàn chân. Không phát hiện vật thể nào nhìn thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con đang dừng hoặc chạy qua ngã tư để đúng bối cảnh nút giao có lưu lượng xe, tăng mưa từ `42` lên `75–85` để thấy tia mưa dưới ánh đèn đường, và đổi vị trí/mẫu người đi bộ (thêm người khuất một phần sau xe buýt).

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường cong tối gần vỉa hè trái và tường đá cao có đèn hắt bên phải; mặt đường hơi bóng ẩm nhưng không thấy hạt mưa rơi. Đuôi xe buýt (`bus #1`) trèo hẳn lên vỉa hè trái ngay sát thân cây (tán lá che nhẹ góc trên trái nóc xe); người đi bộ (`person #3`) lại bước dọc trên mép vỉa hè phía trước phần đuôi xe thay vì băng qua lòng đường. Ở nhánh đường bên phải có 1 xe con màu đỏ sẫm (`car #16`) đang chạy hướng ra xa. So với S-01: có thêm xe con xuất hiện hợp lý, nhưng xe buýt leo vỉa hè và người đi bộ đi trên vỉa hè chưa đúng tình huống băng đường trước xe.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.93`) loại trừ chính xác phần tán lá cây và `person #3` che phía trước; `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`) đều có box và mask sát thân xe, bánh xe. Không có vật thể nào trên ảnh bị thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm hoàn toàn trong lòng đường, không trèo lên vỉa hè hay sát tán cây; đặt lại quỹ đạo `person #3` đi ngang qua làn đường chính và tăng tham số mưa lên `75+`.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Khu phố rộng ban đêm có vỉa hè lát gạch và các chậu hoa bên phải (phía xa sau đầu xe buýt là ki-ốt màu đỏ trên quảng trường); mặt đường bóng nhẹ nhưng không thấy giọt mưa rơi. Xe buýt (`bus #1`) nằm rất gần camera, phần đầu nhô lên trên bó vỉa hè phải sát chậu hoa; `person #3` bước giữa đường phía trước thân xe. Ngay dưới gầm xe buýt bên phải chân người đi bộ chỉ ló ra một vệt cực mảnh của gầm ô tô phía sau (`car #4`). So với S-01: mật độ hiển thị vẫn rất thưa và đầu xe buýt lấn vỉa hè thiếu tự nhiên.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box bám sát vật thể. Riêng **`car #4`** (`vis=0.01`) chỉ lộ một dải mảnh nằm ngang cực mỏng dưới gầm xe buýt — bị che gần như toàn bộ (chỉ thấy khoảng 1%), mắt thường không thể nhận ra là ô tô → **nên lọc bỏ** khỏi tập huấn luyện để tránh gây nhiễu. Ki-ốt đỏ ở nền không thuộc 3 lớp nên không có nhãn là đúng.
- Cần cải thiện kịch bản: Bổ sung bộ lọc hậu xử lý loại bỏ các box có `visibility` quá thấp (dưới `0.15`) hoặc kích thước quá mảnh; lùi vị trí xe buýt vào đúng lòng đường tránh đè vỉa hè phải và tăng mưa lên `75–85`.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong ban đêm có tường chắn bên trái, nhà dân tường trắng mái đỏ bên phải và ánh đèn đường hắt xuống mặt đường ẩm bóng; không thấy hạt mưa rơi rõ. Xe buýt (`bus #1`) nằm ngang giữa đường cong, `person #3` đi bộ phía trước gần bánh trước hướng sang phải, lộ hoàn toàn. So với S-01: trên ảnh chỉ thấy 1 xe buýt và 1 người đi bộ, thiếu hoàn toàn xe con phía trước hay phương tiện nào khác, đồng thời nhân vật và xe buýt lặp lại y hệt các ảnh trước.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ôm sát viền xe, bánh xe, gương chiếu hậu và hình dáng người. Không có đối tượng nào nhìn thấy trên ảnh bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy tự do lọt vào khoảng đường trống bên trái, đổi mẫu nhân vật và trang phục người đi bộ, đặt thêm người bước từ sau xe buýt ra và tăng thông số mưa lên `75+`.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đoạn đường tối có vỉa hè/dải phân cách rộng bên trái và tòa nhà chung cư gạch đỏ cam bên phải; mặt đường ướt bóng phản xạ rõ ánh đèn đỏ dưới gầm xe nhưng thiếu tia mưa rơi. Đuôi xe buýt (`bus #1`) và bánh sau đè hẳn lên vỉa hè bên trái; `person #3` đi bộ phía trước thân xe. Khung hình này có thêm 1 xe con sedan xanh đậm (`car #12`) ở làn bên trái (bị cắt một phần đầu ở mép trái ảnh) và 1 xe con nữa khuất sau xe buýt lộ phần cản trước cùng ánh đèn dưới gầm (`car #7`). So với S-01: đạt hơn về số xe xuất hiện, nhưng xe buýt đặt đè vỉa hè và chưa thấy hạt mưa rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, bị cắt ở mép trái ảnh) được vẽ box và mask bám sát. Riêng **`car #7`** (`vis=0.18`) chỉ lộ dải cản/bánh xe rất thấp dưới gầm xe buýt; tùy bài toán có thể giữ lại làm ca che khuất nặng hoặc lọc bỏ nếu đặt ngưỡng `visibility >= 0.20` vì gần như không thấy thân xe. Không thiếu nhãn đối tượng nào.
- Cần cải thiện kịch bản: Dịch xe buýt sang phải để không leo vỉa hè/dải phân cách trái; tăng cường độ mưa (`75+`) và cho người đi bộ phụ xuất hiện ở mép sau xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Bối cảnh bên trong đường hầm** có tường gạch men trắng bên phải, cột bê tông lớn bên trái và đèn trần sáng hắt bóng xuống mặt đường nhựa; vì ở trong hầm nên không có mưa, mây hay sương ngoài trời — **sai lệch hoàn toàn với điều kiện thời tiết của kịch bản S-01**. Xe buýt (`bus #1`) chắn hết hai làn hầm với đầu xe gần như ép sát vào bó vỉa tường phải; `person #3` đi bộ phía trước gần đuôi xe, còn dưới gầm đuôi xe hắt ánh đèn hậu đỏ và ló ra một vệt rất nhỏ của ô tô phía sau (`car #2`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box chuẩn xác. Tuy nhiên **`car #2`** (`vis=0.03`) chỉ là một dải nhỏ xíu ló dưới gầm sát chân người đi bộ, bị che mất 97% → **nên lọc bỏ** vì quá nhỏ và thiếu hoàn toàn hình dáng xe để nhận biết. Không sót nhãn đối tượng nào.
- Cần cải thiện kịch bản: Loại trừ các vị trí bên trong đường hầm khỏi kịch bản ngoài trời mưa S-01; áp dụng bộ lọc loại nhãn bị che quá nặng (ví dụ `visibility < 0.15`) và diện tích quá nhỏ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố ban đêm trước tòa nhà trắng có nhiều cục nóng điều hòa bên phải; mặt đường ướt bóng phản xạ ánh đèn nhưng thiếu hạt mưa rơi rõ. Phần đầu xe buýt (`bus #1`) nhô hẳn lên trên vỉa hè bên phải; `person #3` đi bộ phía trước thân xe trên vạch kẻ trắng, hướng sang phải và lộ hoàn toàn. So với S-01: trên ảnh chỉ thấy 1 xe buýt và 1 người đi bộ, không có xe con phía trước hay xe/người nào khác, cũng chưa có ca người khuất sau xe buýt.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám sát thân xe, lốp, gương chiếu hậu và cơ thể người. Không phát hiện vật thể nào nhìn thấy mà thiếu nhãn.
- Cần cải thiện kịch bản: Điều chỉnh vị trí đặt xe buýt lùi vào lòng đường tránh trèo vỉa hè phải; thêm 1–2 xe con ở làn bên cạnh/phía sau, tăng `rain` lên `75–85` và tạo thêm người bước ra từ vùng khuất sau xe buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư ban đêm với thảm cỏ bên phải và nhà dân mái dốc phía sau; phần mặt đường góc dưới trái lộ rõ **lỗi vân ô vuông lát gạch lặp lại** khi phản chiếu ánh sáng, trông kém thật và không thấy hạt mưa rơi. Xe buýt (`bus #1`) nằm ngang chắn đường cong với bánh trước sát lề cỏ bên phải, `person #3` bước ngay cạnh bánh sau hướng sang trái, lộ hoàn toàn. So với S-01: khung hình chỉ có 1 xe buýt và 1 người, thiếu xe con phía trước và mật độ giao thông xung quanh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) được gán mask và box ôm sát hình dạng, sạch sẽ. Không có vật thể nào trên ảnh bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Chỉnh vật liệu mặt đường để khắc phục lỗi phản chiếu dạng ô vuông, tăng thông số mưa (`75+`) để thấy giọt mưa rơi, đồng thời bổ sung xe con và người đi bộ thứ hai ở phía sau xe buýt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố tối có hàng rào gạch bên phải và tòa nhà mờ xa bên trái; mặt đường tiếp tục lộ **vết ghép ô vuông phản chiếu khá rõ ở góc dưới trái**, ánh đèn đường sáng nhưng không thấy hạt mưa rơi. Xe buýt (`bus #1`) chắn ngang đường với bánh trước sát mép cỏ bên phải; `person #3` đi bộ ở giữa đường phía trước thân xe, lộ hoàn toàn. So với S-01: toàn ảnh chỉ có 1 xe buýt và 1 người, hoàn toàn thiếu xe con phía trước, xe chạy tự do và người khuất sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám sát, chính xác, không dính cột hay tường nền. Không thấy vật thể nào thiếu nhãn.
- Cần cải thiện kịch bản: Khắc phục lỗi lặp ô trên mặt đường khi ướt, nâng số lượng xe/người xuất hiện gần camera để không bị cảnh trống trơn chỉ có 2 đối tượng, và tăng mưa lên `75+`.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố rộng ban đêm bên cạnh tòa chung cư nhiều tầng có ban công và cửa gara bên phải; mặt đường ẩm bóng có vệt ghép ô nhẹ ở tiền cảnh, không thấy hạt mưa rơi. Xe buýt (`bus #1`) nằm rất gần camera, chắn phần lớn làn đường, đầu xe chếch nhẹ về lề phải; `person #3` đi bộ ngay trước bánh sau xe buýt, mặt hướng sang trái, không bị che khuất. So với S-01: dù đường rộng nhưng không thấy thêm bất kỳ ô tô hay người đi bộ nào khác, chưa đạt mật độ giao thông mong muốn.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box ôm rất sát lốp, thân xe, gương chiếu hậu và người. Không có vật thể nào bị sót nhãn.
- Cần cải thiện kịch bản: Phân bố xe chạy tự do ở các làn bên trái hoặc khoảng trống hai đầu xe buýt để lọt vào góc nhìn camera, tăng cường độ mưa (`75–85`) và đa dạng hóa mẫu người đi bộ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường cong tối sát tường chắn đá khối cao bên phải, có quầng sương nhẹ quanh cột đèn cao áp bên trái (`sương 12`) và mặt đường bóng ẩm nhưng không thấy tia mưa rơi. **Vị trí xe buýt (`bus #1`) phi thực tế: đầu xe hướng vuông góc ép sát vào bức tường đá** (đèn pha rọi sáng rực lên mặt tường), còn đuôi xe vươn qua mép vỉa hè trái. `person #3` đi bộ phía trước thân xe. Phía sau đuôi xe buýt bên trái ló một góc nhỏ đuôi xe con (`car #17`) và dưới gầm sau ló thêm một vệt cực mỏng của `car #2`. So với S-01: có xe phía sau nhưng thế đặt xe buýt đâm tường là lỗi kịch bản rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có nhãn chuẩn xác. Với hai xe bị che: **`car #2`** (`vis=0.03`) chỉ là một dải mỏng xíu nằm sát mặt đất dưới gầm xe buýt (bị che 97%) → **nên lọc bỏ** vì không thể nhận dạng. Còn **`car #17`** (`vis=0.27`) lộ rõ một góc đuôi và đèn xe ở mép trái xe buýt → **có thể giữ lại** làm ca bị che khuất một phần vì vẫn nhìn thấy hình khối xe. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cấm đặt xe buýt quay đầu trực diện vào tường chắn bên đường; lọc bỏ các mảnh nhãn bị che quá nặng (`visibility < 0.15`), và tăng hiệu ứng mưa rơi.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đoạn đường cong tối sát tường đá bên phải giống ảnh 13; mặt đường bóng ẩm có vạch kẻ làn, sương nhẹ ở xa nhưng thiếu tia mưa rơi. `bus #1` vẫn nằm ngang đường hướng thẳng đầu về phía tường đá; `person #3` đi bộ trước phần giữa-sau thân xe. Trên làn nhánh bên phải có 1 xe con thể thao màu đỏ (`car #14`) chạy ngang rõ nét (mũi xe chạm sát mép phải ảnh). So với S-01: có thêm `car #14` đúng tinh thần kịch bản, nhưng thế xe buýt hướng vào tường đá và chưa có người khuất sau xe vẫn là hạn chế.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, chạm sát mép phải khung hình) có box và mask rất sát. Không có đối tượng nào bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Xoay hoặc đặt xe buýt tại đoạn đường hợp lệ không đâm thẳng vào tường đá; tăng hạt mưa rơi (`75+`) và đặt thêm người bước từ sau xe buýt ra.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Vẫn là góc đường cong sát tường đá bên phải; **bánh sau của `bus #1` trèo đè và lún nhẹ vào mép bó vỉa hè bên trái**, còn đầu xe hướng sát vào bức tường đá bên phải; `person #3` đi bộ gần bánh trước, lộ hoàn toàn. So với S-01: trên ảnh chỉ có 1 xe buýt và 1 người đi bộ, không thấy xe con phía trước hay phương tiện khác, thiếu hạt mưa rơi rõ.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ôm sát đúng phần nhìn thấy kể cả vị trí bánh xe đè mép vỉa hè. Không có vật thể nào thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra tiếp xúc giữa bánh xe với mặt đường để không đặt xe buýt trèo vỉa hè trái hay hướng vào tường đá; bổ sung thêm xe/người trong tầm nhìn và tăng `rain` lên `75+`.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đoạn đường hai làn có vỉa hè, băng ghế công viên và thùng rác bên phải; mặt đường hơi ẩm bóng dưới ánh đèn nhưng thiếu hạt mưa rơi. `bus #1` nằm chắn ngang đường (đuôi xe chớm sát vạch vỉa hè trái); `person #3` đi bộ ngay sát bánh trước hướng sang phải. Bên phải trên vỉa hè có thêm **`person #7`** (nữ mặc áo xanh, quần tối màu) đứng quay mặt về phía camera. So với S-01: có 2 người đi bộ giúp đa dạng hơn, nhưng `person #7` đứng hẳn trên vỉa hè (không khuất sau xe buýt) và khung hình không thấy ô tô nào.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều có mask và box bám sát cơ thể, sạch sẽ. Không phát hiện vật thể nào thiếu nhãn.
- Cần cải thiện kịch bản: Đặt người đi bộ phụ (`person #7`) di chuyển ở mép hoặc sau đầu/đuôi xe buýt để tạo ca che khuất một phần, thêm xe con lưu thông trên đường và tăng mưa lên `75–85`.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng ban đêm gần cầu vượt dầm đỏ phía xa bên trái và tường gạch bên phải; bề mặt nhựa đường phía dưới lộ **vân ô vuông lặp lại rất rõ khi phản chiếu ánh sáng**, không thấy hạt mưa rơi. `bus #1` chắn ngang giữa đường, `person #3` đi bộ gần bánh sau hướng sang trái, lộ hoàn toàn. So với S-01: khung hình chỉ có 1 xe buýt và 1 người, thiếu hoàn toàn xe con phía trước, thiếu người khuất sau xe buýt và lặp lại y hệt nhân vật chính.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát, chính xác. Không có đối tượng nào bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Chỉnh vật liệu mặt đường ướt giảm lỗi chia ô vuông, tăng mật độ xe/người xuất hiện quanh camera, nâng thông số mưa và đổi mẫu/tư thế người đi bộ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đoạn đường tối có vỉa hè lát gạch bên trái và hàng rào gỗ trắng cùng cây xanh bên phải; mặt đường ướt bóng phản xạ ánh đèn đường nhưng không thấy giọt mưa rơi. `bus #1` nằm rất gần camera, **phần đuôi xe vươn dài trùm hẳn lên vỉa hè bên trái**; `person #3` đi bộ ở giữa phía trước thân xe, lộ hoàn toàn. So với S-01: không thấy bất kỳ xe con hay người đi bộ nào khác trên đường, chưa đạt mật độ đông đúc hay có người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask chuẩn xác, sát mép xe và người. Không thiếu nhãn vật thể nào.
- Cần cải thiện kịch bản: Dịch tọa độ đặt xe buýt thu gọn vào lòng đường để không trèo vỉa hè trái; bố trí thêm xe con và người đi bộ ở hai bên lọt vào góc nhìn camera, và tăng mưa lên `75+`.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn ban đêm có hệ thống đèn tín hiệu giao thông hai bên (đèn đỏ ở các trụ ngoài, ánh đèn xanh xuyên qua kính xe buýt); mặt đường bóng ẩm nhẹ nhưng không thấy hạt mưa rơi. `bus #1` đậu chắn ngang qua vạch dừng của ngã tư, `person #3` bước đi ngay cạnh thân xe với góc người nhìn nghiêng khá mảnh. So với S-01: một ngã tư lớn nhưng chỉ có duy nhất 1 xe buýt và 1 người đi bộ, không thấy xe con nào dừng hay chạy qua giao lộ, cũng chưa có người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và bounding box bám sát chính xác theo dáng người mảnh khi nhìn nghiêng. Không có vật thể nào sót nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm xe con đang dừng đèn đỏ hoặc lưu thông tại các nhánh ngã tư, tăng cường hiệu ứng mưa (`75+`) và đặt thêm người đi bộ ló ra từ sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường dưới dầm cầu đường sắt trên cao màu vàng ban đêm; mặt đường bóng ẩm phản chiếu đèn, không thấy hạt mưa rơi rõ. **Đầu xe buýt (`bus #1`) bị đặt sát mép vỉa hè phải đến mức mũi xe ép sát và gần như chạm vào trụ bê tông cầu cạn** bên phải (thiếu tự nhiên về va chạm); `person #3` đi bộ gần bánh trước, lộ hoàn toàn. So với S-01: không thấy xe con hay người đi bộ nào khác trên đường, chưa có ca che khuất người.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask sát vật thể. Không thiếu nhãn vật thể nào.
- Cần cải thiện kịch bản: Bổ sung kiểm tra khoảng cách tối thiểu tới trụ cầu/cột cố định khi đặt xe buýt; thêm xe con trong góc nhìn camera, thay đổi nhân vật đi bộ và tăng hiệu ứng mưa rơi.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường tối có cầu vượt dầm vàng phía sau; mặt đường bóng ướt phản chiếu đèn pha xe khá rõ, nhưng vẫn không thấy hạt mưa rơi. `bus #1` nằm chắn ngang (đuôi hơi chớm vạch vàng bên trái), `person #3` đi bộ gần bánh sau hướng sang phải. Phía sau đuôi xe buýt bên trái có 1 xe con xanh đậm (`car #4`) bật đèn pha bị xe buýt che gần một nửa thân sau, và dưới gầm xe buýt ngay sát mũi chân `person #3` lộ một chấm cực nhỏ của `car #2`. So với S-01: có xe con tương tác phía sau khá tốt, nhưng thiếu mưa rơi rõ và `person #3` vẫn đi hẳn phía trước không bị che.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`) được gán mask và box sát phần nhìn thấy (`car #4` bị che nửa sau rất hợp lý để giữ làm ca che khuất). Ngược lại, **`car #2`** (`vis=0.00`) chỉ là một chấm xanh bé xíu vài pixel dưới gầm xe buýt gần chân người đi bộ (bị che gần 100%) → **bắt buộc phải lọc bỏ** vì không còn giá trị nhận diện. Không thiếu nhãn vật thể nào.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc loại bỏ các nhãn quá nhỏ hoặc `visibility` gần bằng `0` như `car #2`; tăng mưa lên `75+` và bổ sung người đi bộ khuất sau xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Bối cảnh bên trong đường hầm** có cột bê tông khổng lồ bên trái và tường gạch men trắng bên phải — hoàn toàn **không phù hợp điều kiện ngoài trời mưa, mây, sương của kịch bản S-01**. Cột bê tông bên trái che khuất một phần đuôi xe buýt (`bus #1`), tạo tình huống xe buýt bị che khuất một phần; `person #3` đi bộ phía trước xe, lộ hoàn toàn. Không thấy xe con hay người nào khác trên đường hầm.
- Nhận xét nhãn: Mask và bounding box của `bus #1` (`vis=0.86`) cắt bám sát theo mép nghiêng của cột hầm che phần đuôi xe rất chính xác; `person #3` (`vis=1.00`) cũng có nhãn sát chuẩn. Không có đối tượng nào thiếu nhãn.
- Cần cải thiện kịch bản: Loại bỏ các vị trí trong đường hầm khỏi danh sách sinh dữ liệu của S-01 để đảm bảo cảnh ngoài trời mưa đúng kịch bản (nếu muốn giữ dữ liệu đường hầm thì nên tách thành kịch bản riêng).

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường dưới dầm cầu vượt thép màu vàng ban đêm; mặt đường ẩm bóng phản chiếu ánh đèn, không thấy hạt mưa rơi rõ. **`bus #1` có bánh trước bên phải trèo đè hẳn lên bó vỉa hè cao bên phải** (lỗi tiếp xúc địa hình); `person #3` đi bộ ở giữa phía trước thân xe, lộ hoàn toàn. So với S-01: khung hình chỉ có 1 xe buýt và 1 người, thiếu xe con phía trước, thiếu người khuất sau xe và lặp lại bối cảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) được gán box và mask bám sát chính xác kể cả phần lốp đang nằm trên mép vỉa hè. Không có vật thể nào bị bỏ sót nhãn.
- Cần cải thiện kịch bản: Ràng buộc vùng đặt xe buýt nằm gọn trong lòng đường cách mép bó vỉa tối thiểu `0.5 m` để bánh xe không leo vỉa hè; tăng mật độ xe/người quanh camera và tăng hiệu ứng mưa rơi.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Cảnh bên trong đường hầm cong** có nhiều cột trụ bê tông; xuất hiện **lỗi mô phỏng nghiêm trọng khi xe buýt `bus #1` xuyên thẳng qua giữa cột bê tông lớn** (đuôi xe lòi bên trái cột, thân trước ở bên phải cột), đồng thời **sai bối cảnh thời tiết ngoài trời mưa S-01**. `person #3` đứng sát ngay vùng bóng tối đen của chân cột phía trước xe, rất khó quan sát phần thân trên bằng mắt thường do thiếu sáng và trùng nền tối. Không thấy xe con nào trong hầm.
- Nhận xét nhãn: Dù xe buýt bị xuyên cột một cách phi lý, mask và box của `bus #1` (`vis=0.66`) vẫn tách riêng phần nhìn thấy ở hai bên cột khá chuẩn; `person #3` (`vis=1.00`) được gán mask và box chính xác ngay cả trong vùng bóng tối. Tuy nhiên ảnh bị lỗi xuyên cột nặng như thế này không nên giữ vào tập huấn luyện chính.
- Cần cải thiện kịch bản: Cấm đặt cảnh bên trong đường hầm cho kịch bản S-01 và bắt buộc kiểm tra va chạm khối 3D với trụ cột/tường trước khi chụp frame để loại bỏ tuyệt đối lỗi xuyên vật thể.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư ban đêm có **vạch kẻ sang đường rõ nét** ở tiền cảnh (rất hợp ngữ cảnh băng qua đường); ánh sáng khá tối, mặt đường ẩm bóng nhẹ nhưng không thấy hạt mưa rơi. `bus #1` nằm ngay sau vạch qua đường, `person #3` đang bước ngang trên vạch sang đường phía trước đầu xe buýt. Sau đầu xe buýt bên phải có 1 xe con màu đỏ (`car #6`) đang bật đèn pha, và dưới gầm bánh sau xe buýt ló một chấm siêu nhỏ của `car #2`. So với S-01: có vạch sang đường và xe con rất tự nhiên, nhưng mưa còn yếu.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`) có box và mask sát vật thể (`car #6` bị che hơn một nửa, hợp lý để giữ làm ca che khuất vừa). Ngược lại, **`car #2`** (`vis=0.00`) chỉ là đốm nhiễu bé xíu vài pixel dưới gầm bánh sau → **bắt buộc phải lọc bỏ**. Không sót nhãn đối tượng nào.
- Cần cải thiện kịch bản: Giữ cấu hình vị trí gần vạch qua đường như frame này; thêm bộ lọc hậu xử lý loại bỏ box quá nhỏ và `visibility` gần bằng `0` như `car #2`, tăng mưa lên `75+` và thêm người bước từ sau xe buýt ra.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới gầm đường sắt trên cao (dầm vàng) ban đêm; mặt đường lộ **vân ô vuông lát gạch phản chiếu**, không thấy hạt mưa rơi. `bus #1` chắn ngang đường với đầu xe hướng sát lên vỉa hè phải; `person #3` đi bộ ở giữa phía trước thân xe. Xa tít cuối con đường bên trái dưới gầm cầu có một đốm sáng cực nhỏ của chiếc xe con ở rất xa (`car #4`). So với S-01: thiếu xe ở cự ly gần và chưa có mưa rơi rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box sát chuẩn. Đáng chú ý **`car #4`** (`vis=1.00`): tuy không bị vật nào che khuất nhưng do ở quá xa nên chỉ như một vệt bé tí dưới gầm cầu, mắt thường hầu như không phân biệt được là xe → **nên lọc bỏ** theo ngưỡng diện tích tối thiểu vì quá nhỏ để mô hình học. Không sót nhãn.
- Cần cải thiện kịch bản: Áp dụng bộ lọc diện tích tối thiểu để loại các xe quá xa nhỏ xíu như `car #4`; đưa xe chạy tự do lại gần camera hơn và tăng mưa lên `75+`.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: **Cảnh cửa/trong đường hầm tối**, mảng tường hầm lớn bên trái chiếm hơn 1/3 khung hình và che mất phần đuôi xe buýt `bus #1`, bên phải là tường gạch men trắng. Không có mưa rơi vì ở khu vực hầm (**sai bối cảnh ngoài trời mưa của S-01**); `person #3` đứng sát mép tường tối ở góc khuất phía trước đuôi xe buýt, thân người rất tối và hòa lẫn vào bóng tường, chỉ hơi sáng ở phần chân dưới ánh đèn. Không thấy xe con nào trong ảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) có mask và box cắt chính xác theo rìa tường hầm che bên trái; `person #3` (`vis=1.00`) được phân đoạn mask và box rất sát dù vùng tối gần như mất tương phản trên ảnh gốc. Không có vật thể nào thiếu nhãn.
- Cần cải thiện kịch bản: Loại trừ các điểm chụp trong/ngay cửa hầm khỏi kịch bản S-01 ngoài trời mưa; tăng chiếu sáng hoặc đèn pha xe để người đi bộ trong vùng tối không bị chìm hoàn toàn vào nền.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố rộng ban đêm cạnh tòa nhà ban công nhiều tầng bên phải (bên trái phía xa trên vỉa hè có ki-ốt nhỏ); mặt đường ẩm bóng phản xạ ánh đèn nhưng thiếu hạt mưa rơi. `bus #1` nằm chắn ngang đường (đầu hướng sang phải), `person #3` đi bộ phía trước gần đầu xe. Điểm tích cực là trên vỉa hè bên phải có thêm **`person #29`** (nam mặc áo carô, quần tối màu, đứng quay lưng), giúp đa dạng dáng và trang phục người đi bộ, nhưng trên đường vẫn không thấy ô tô nào và cả 2 người đều không bị che khuất bởi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) đều có mask và box bám sát, chính xác. Ki-ốt ở nền không thuộc 3 lớp nên không có nhãn là đúng.
- Cần cải thiện kịch bản: Giữ sự đa dạng mẫu nhân vật như `person #29` cho cả người băng đường chính, đặt thêm người bước từ phía sau xe buýt ra, bổ sung xe con lọt vào khung hình và tăng thông số mưa lên `75+`.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu xanh bên trái và đèn đỏ khuất sau nóc xe buýt; mặt đường bóng ẩm nhẹ, góc phải trên vỉa hè có vũng sáng phản chiếu dạng ô lưới nhẹ, không thấy hạt mưa rơi rõ. `bus #1` nằm ngang qua vạch dừng, bánh trước sát mép vỉa hè phải cạnh cột đèn giao thông; `person #3` đi bộ gần giữa-sau xe, mặt hướng sang phải, lộ hoàn toàn. Giao lộ hoàn toàn vắng xe cộ khác, chưa đạt mật độ S-01.
- Nhận xét nhãn: Mask và bounding box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ôm sát chính xác, tách bạch sạch với cột đèn giao thông sát đầu xe buýt. Không phát hiện vật thể thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe con ở các nhánh ngã tư để đúng mật độ giao thông và kịch bản "có xe con phía trước", tăng cường mưa rơi (`75+`) và thêm ca người khuất một phần sau xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đoạn đường cong tối áp sát bức tường đá cao bên phải giống các ảnh 13–15; mặt đường ẩm bóng có vân ô vuông nhẹ, không thấy giọt mưa rơi. **`bus #1` tiếp tục đặt trong tư thế đầu xe ép thẳng vào bức tường đá bên phải** (đèn pha rọi quầng sáng mạnh lên tường, phi thực tế); `person #3` đi bộ phía trước gần đầu xe. Dưới gầm phần đuôi xe buýt bên trái có `car #2` nằm khuất phía sau, lộ dải gầm, bánh xe và ánh đèn hậu đỏ hắt xuống mặt đường.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box chuẩn xác. Riêng **`car #2`** (`vis=0.09`) chỉ là một dải ngang rất dẹt dưới gầm xe buýt (bị che mất 91% phần thân trên) → **nên lọc bỏ** vì không thấy thân/nóc xe, dễ khiến mô hình học nhầm vệt gầm xe là cả chiếc ô tô. Không sót nhãn vật thể nào.
- Cần cải thiện kịch bản: Ngăn xe buýt đặt quay đầu trực diện vào tường chắn bên đường; áp dụng ngưỡng lọc `visibility >= 0.15` để loại các ca ló gầm như `car #2`, tăng mưa rơi rõ và thay đổi mẫu người đi bộ.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
  1. **Đặt xe buýt và kịch bản nhân vật thiếu tự nhiên, lặp lại đơn điệu:** Cả 30 ảnh đều chỉ dùng đúng 1 mẫu xe buýt trắng-xanh `CARLA` và gần như cùng 1 mẫu người đi bộ chính (`person #3` mặc đồ nâu vàng) đi bộ hoàn toàn ở **phía trước** xe buýt (`vis=1.00`; chỉ có 2/30 ảnh là `8a6f0943.png` và `e04b23dc.png` thấy thêm người thứ 2 đứng trên vỉa hè), chưa tạo được tình huống người khuất hoặc bất ngờ ló ra từ sau xe buýt. Nhiều ảnh còn mắc lỗi vị trí nặng: xe buýt xuyên cột đường hầm (`ba18d40f.png`), xuyên thân cây (`097fbf54.png`), trèo lên vỉa hè (`1ec8b76a.png`, `2b359456.png`, `3c3a5540.png`, `72f550e0.png`, `96ed17c4.png`, `b5167bd2.png`), ép đầu thẳng vào tường đá (`659549ba.png`, `6b3f55f3.png`, `f49a4e3a.png`), hoặc chụp trong đường hầm (`40394169.png`, `aa16401a.png`, `ba18d40f.png`, `dc597ecd.png`).
  2. **Mật độ giao thông hiển thị quá thưa so với S-01 & thời tiết mưa chưa đạt:** Kịch bản đặt tối đa 40 xe và 20 người, nhưng đa số các ảnh chỉ thấy mỗi 1 xe buýt và 1 người đi bộ (chỉ một số ít ảnh có thêm 1–2 ô tô hoặc thêm 1 người trên vỉa hè). Ngoài ra, thông số `Mưa 42` chỉ làm mặt đường hơi bóng ẩm (nhiều ảnh lộ lỗi vân ô vuông lặp lại như `506e3c94.png`, `5b7d2bfe.png`, `8ebd5b5d.png`, `d5f2d73a.png`), hoàn toàn không thấy hạt mưa rơi rõ, và 4 ảnh chụp trong đường hầm không có thời tiết ngoài trời.
  3. **Tồn tại nhiều nhãn siêu nhỏ và bị che gần hết (`visibility` cực thấp):** Dù mask và box bám sát vật thể, bộ nhãn vẫn giữ lại những mẩu đối tượng không còn khả năng nhận diện như 6 mảnh xe ló gầm dưới xe buýt (`2b359456.png` `vis=0.01`, `40394169.png` `vis=0.03`, `659549ba.png` `vis=0.03`, `a3cc7d29.png` `vis=0.00`, `cac46a37.png` `vis=0.00`, `f49a4e3a.png` `vis=0.09`) và 1 xe ở quá xa nhỏ li ti (`d5f2d73a.png` `car #4`). Nếu không lọc bỏ trước khi huấn luyện sẽ gây nhiễu nặng cho mô hình nhận diện.
- Tình huống còn thiếu: 
  - Người đi bộ (đặc biệt là trẻ em) **bị che khuất một phần và bất ngờ bước ra từ phía sau/đầu xe buýt** đang đỗ sát lề đường.
  - Mưa lớn ban đêm có **hạt mưa rơi rõ, vệt nước và ánh đèn pha chói phản xạ phức tạp trên mặt đường**.
  - Bối cảnh giao thông đa dạng hơn (gần thực tế Việt Nam): ngõ hẹp nhiều người và xe đỗ, giờ tan tầm đông đúc nhiều phương tiện/người đi xe hai bánh, điều kiện sương mù dày hoặc ngược sáng gắt, và đa dạng ngoại hình/tư thế người đi bộ + loại xe.
- Đề xuất kịch bản cho lần chạy sau: 
  - **Lọc vị trí & kiểm tra va chạm:** Loại bỏ các vị trí trong đường hầm khi chạy kịch bản ngoài trời mưa S-01; bắt buộc kiểm tra va chạm 3D với cây, cột, tường chắn và giữ khoảng cách tối thiểu tới bó vỉa (`>= 0.5 m`) khi đặt xe buýt; tránh đặt đầu xe buýt hướng vuông góc trực diện vào tường chắn.
  - **Thời tiết & ánh sáng:** Tăng mưa từ `42` lên `75–85` kèm hiệu ứng hạt mưa rơi nhìn thấy rõ; chỉnh vật liệu mặt đường ướt tránh lặp ô vuông; giữ mặt trời `-8°` kết hợp đèn pha/đèn phanh xe buýt và xe con bật sáng rõ.
  - **Diễn viên & hành vi:** Mở rộng mẫu xe buýt và đa dạng hóa ngoại hình/chiều cao/trang phục người đi bộ (bao gồm trẻ em); thiết kế người đi bộ bước từ **phía sau hoặc mép đầu/đuôi xe buýt** ra lòng đường để tạo chuỗi ảnh che khuất tăng dần mức hiển thị, đồng thời đảm bảo có thêm xe con và người khác lọt vào góc nhìn camera.
  - **Bộ lọc chất lượng nhãn xuất ra:** Lọc bỏ các box có diện tích quá nhỏ (ví dụ dưới ~`20×20` px) hoặc `visibility < 0.15` để loại nhiễu ló gầm vài pixel và xe quá xa; giữ lại các ca che khuất hợp lý như `car #4` (`vis=0.58`), `car #6` (`vis=0.46`), `car #17` (`vis=0.27`).
