# QR_CODE_GENERATOR
A Python-based application that generates QR codes for websites, text, email addresses, and phone numbers. Users can enter their information, customize QR code colors, and save the generated QR code as an image file..


import qrcode as qr

try:
    print("\n===== SMART QR GENERATOR =====")
    print("1. Website")
    print("2. Text")
    print("3. Email")
    print("4. Phone Number")

    choice = input("Choose an option: ")

    if choice == "1":
        data = input("Enter URL: ").strip()
        if not data.startswith(("https://", "http://")):
            raise ValueError("Invalid URL!")

    elif choice == "2":
        data = input("Enter text: ").strip()

    elif choice == "3":
        data = "mailto:" + input("Enter email: ").strip()

    elif choice == "4":
        data = "tel:" + input("Enter phone number: ").strip()

    else:
        raise ValueError("Invalid choice!")

    if not data or data in ("mailto:", "tel:"):
        raise ValueError("Input cannot be empty!")

    filename = input("Enter file name: ").strip()

    if not filename:
        raise ValueError("File name cannot be empty!")

    color = input("Enter QR color (black/blue/green): ").strip().lower()

    if color not in ("black", "blue", "green"):
        raise ValueError("Invalid color!")

    img = qr.QRCode(box_size=10, border=4)
    img.add_data(data)
    img.make(fit=True)

    qr_img = img.make_image(
        fill_color=color,
        back_color="white"
    )

    qr_img.save(filename + ".png")

    print("QR Code generated successfully!")
    qr_img.show()

except Exception as e:
    print("Error:", e)

