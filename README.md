# reverse-linked-list
# leetcode 206 solution in python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        node = None
        while head:
            temp = head.next
            head.next = node
            node = head
            head = temp
        return node
