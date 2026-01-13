# search-for-an-element-in-a-list
L = [2, 58, 95, 999, 65, 32, 15, 1, 7, 45]
n = int(input("Enter the number to be searched: "))
found = 0

for i in range(len(L)):
    if L[i] == n:
        print("Item found at position:", i + 1)
        found = 1
        break

if found == 0:
    print("Item not found")
