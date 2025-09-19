# numb-randomizer
[guess_number.py](https://github.com/user-attachments/files/22418910/guess_number.py)
# guess_number.py
import random
number = random.randint(1, 20)
print("1 dan 20 gacha son toping")

for i in range(5):
    guess = int(input("Taxminingiz: "))
    if guess == number:
        print("Tabriklaymiz! To'g'ri topdingiz.")
        break
    elif guess < number:
        print("Katta son o'ylang!")
    else:
        print("Kichik son o'ylang!")
else:
    print("Yutqazdingiz. Son:", number)
