mahsulotlar = {
    "1": ["Suv", 3],
    "2": ["Kola", 7],
    "3": ["Shokolad", 9],
    "4": ["Chips", 6],
    "5": ["Pechenye", 5]
}

davom = "ha"

print("Vending avtomatga xush kelibsiz!")

while davom == "ha":
    print()
    pul = int(input("Pul kiriting ($): "))

    print()
    print("Mahsulotlar:")
    print("1 - Suv - $3")
    print("2 - Kola - $7")
    print("3 - Shokolad - $9")
    print("4 - Chips - $6")
    print("5 - Pechenye - $5")

    tanlov = input("Mahsulot raqamini tanlang: ")

    if tanlov in mahsulotlar:
        nom = mahsulotlar[tanlov][0]
        narx = mahsulotlar[tanlov][1]

        if pul >= narx:
            qaytim = pul - narx
            print("Marhamat, sizning", nom, "ingiz tayyor!")
            print("Qaytim:", qaytim, "so'm")
        else:
            kerak = narx - pul
            print("Pulingiz yetmaydi! Yana", kerak, "so'm kerak.")
            print("Pulingiz qaytarildi:", pul, "so'm")
    else:
        print("Bunday raqam yo'q!")
        print("Pulingiz qaytarildi:", pul, "so'm")

    print()
    davom = input("Yana xarid qilasizmi? (ha/yo'q): ")

print("Xaridingiz uchun rahmat! Xayr!")
