# Elements-Appearing-More-than-25-in-Sorted-Array
class Solution:
    def findSpecialInteger(self, arr: list[int]) -> int:
        count=Counter(arr)
        for i,c in count.items():
            if c>len(arr)//4:
                return i
