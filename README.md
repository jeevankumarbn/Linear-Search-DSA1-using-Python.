pos = -1
def search(arr, n):

    for i in range(0, len(arr)):
        
        if arr[i] == n:
            globals()['pos'] = i
            return True
            i += 1
    return False

arr = list(map(int, input().split()))
n = int(input())


if search(arr, n):
    print("Found at position:",pos+1)
else:
    print("Not found.")
