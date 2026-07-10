# Khởi tạo một danh sách trống để lưu trữ các khoản chi tiêu
# Mỗi khoản chi tiêu sẽ là một từ điển gồm: mục và số_tiền
danh_sach_chi_tieu = []

def them_chi_tieu():
    #Hàm để thêm một khoản chi tiêu mới
    muc = input("Nhập tên khoản chi tiêu (Ví dụ: Ăn sáng, Tiền xăng,...): ")
    # Sử dụng try-except để tránh lỗi nếu người dùng nhập chữ thay vì nhập số
    try:
        so_tien = float(input("Nhập số tiền (VNĐ): "))
        # Tạo một từ điển lưu thông tin
        khoan_chi = {"muc": muc, "so_tien": so_tien}
        # Thêm vào danh sách tổng
        danh_sach_chi_tieu.append(khoan_chi)
        print(shadow_line)
        print(f"       Thêm thành công: '{muc}' - {so_tien:,} VNĐ")
    except ValueError:
        print("Lỗi: Vui lòng nhập số tiền bằng số!")


def xem_danh_sach():
    #Hàm hiển thị toàn bộ các khoản đã chi
    if not danh_sach_chi_tieu:
        print("\nBạn chưa có khoản chi tiêu nào trong danh sách.")
        return

    print("\n=== DANH SÁCH CHI TIÊU HIỆN NAY ===")
    tong_tien = 0
    # Duyệt qua từng khoản chi trong danh sách kèm theo số thứ tự (stt)
    for stt, khoan_chi in enumerate(danh_sach_chi_tieu, 1):
        print(f"{stt}. {khoan_chi['muc']}: {khoan_chi['so_tien']:,} VNĐ")
        tong_tien += khoan_chi["so_tien"]

    print("-" * 35)
    print(f">>> TỔNG CỘNG: {tong_tien:,} VNĐ")


# --- CHƯƠNG TRÌNH CHÍNH (VÒNG LẶP MENU) ---
shadow_line = "=" * 40

while True:
    print("\n" + shadow_line)
    print("      ỨNG DỤNG QUẢN LÝ CHI TIÊU      ")
    print(shadow_line)
    print("1. Thêm khoản chi tiêu mới")
    print("2. Xem danh sách & Tổng chi tiêu")
    print("3. Thoát phần mềm")
    print(shadow_line)

    luachon = input("Chọn chức năng (1-2-3): ")

    if luachon == "1":
        them_chi_tieu()
    elif luachon == "2":
        xem_danh_sach()
    elif luachon == "3":
        print("\nCảm ơn bạn đã sử dụng phần mềm. Tạm biệt!")
        break  # Thoát khỏi vòng lặp while, kết thúc chương trình
    else:
        print("\nLựa chọn không hợp lệ! Vui lòng chọn lại từ 1 đến 3.")