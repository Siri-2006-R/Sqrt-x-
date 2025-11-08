# Sqrt-x-
class Solution(object):     def mySqrt(self, x):         l,r=0,x         while l&lt;=r:             m=(l+r)//2             if m*m==x:return m             if m*m&lt;x:l=m+1             else:r=m-1         return r        
