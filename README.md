# add-two-numbers
class Solution(object):     def addTwoNumbers(self, l1, l2):         d=ListNode(0);c=d;k=0         while l1 or l2 or k:          v1=l1.val if l1 else 0;v2=l2.val if l2 else 0          k,v=divmod(v1+v2+k,10)          c.next=ListNode(v);c=c.next          l1=l1.next if l1 else None;l2=l2.next if l2 else None         return d.next         
