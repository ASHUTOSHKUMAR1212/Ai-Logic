# Ai-Logic

## 1 - B
## 2 - B
## 3 - B
## 4 - B
## 5 - B
## 6 - B
## 7 - B
## 8 - B
## 9 - B
## 10 - B
## 11- B
## 12- B
## 13- B
## 14- B
## 15- B
## 16- B
## 17- B
## 18- B
## 19 - B
## 20 - B

## PART B=

## 1-
def find_min(nums):
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            left = mid + 1
        else:
            right = mid

    return nums[left]


## 2-
def length_of_longest_substring(s):
    last_seen = {}
    left = 0
    max_length = 0

    for right, char in enumerate(s):
        if char in last_seen and last_seen[char] >= left:
            left = last_seen[char] + 1

        last_seen[char] = right
        max_length = max(max_length, right - left + 1)

    return max_length


## 3- 

def next_permutation(nums):
    n = len(nums)

    # 1. Find the first decreasing element from the right
    i = n - 2
    while i >= 0 and nums[i] >= nums[i + 1]:
        i -= 1

    # 2. If a next permutation exists
    if i >= 0:
        # Find the smallest element greater than nums[i]
        j = n - 1
        while nums[j] <= nums[i]:
            j -= 1

        nums[i], nums[j] = nums[j], nums[i]

    # 3. Reverse the suffix
    left, right = i + 1, n - 1
    while left < right:
        nums[left], nums[right] = nums[right], nums[left]
        left += 1
        right -= 1

    return nums


