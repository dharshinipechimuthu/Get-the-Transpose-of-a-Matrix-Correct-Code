# Get-the-Transpose-of-a-Matrix-Correct-Code
A = [
    [5, 4, 3],
    [2, 4, 6],
    [4, 7, 9],
    [8, 1, 3]
]

transResult = [
    [0, 0, 0, 0],
    [0, 0, 0, 0],
    [0, 0, 0, 0]
]

for i in range(len(A)):
    for j in range(len(A[0])):
        transResult[j][i] = A[i][j]

print("The transpose of matrix A is:")
for row in transResult:
    print(row)

Output:
[5, 2, 4, 8]
[4, 4, 7, 1]
[3, 6, 9, 3]
