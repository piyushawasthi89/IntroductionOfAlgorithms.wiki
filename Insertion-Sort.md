Insertion sort is one of the very primitive sorting algorithms. The book takes the perfect example to help me understand the algorithm.

Given an empty hand and deck of cards. You pick a card from the top of deck one by one and place them in your hand in sorted order.

For e.g. 
deck = {3,2,4,-1,0,8,4}

hand = {}

### First pick '3' and place it in your hand. As hand does not have any card therefore it is sorted even after placing 3.
deck = {2,4,-1,0,8,4}

hand = {3}

### At second step you pick '2' and find its right position in your hand by comparing it to the cards you have in your hand i.e. '3' in our case. '2' should be placed before '3'
deck = {4,-1,0,8,4}

hand = {2,3}

### At third step we pick '4' and compare it with our hand. As you can see '3' is already smaller than '4' and the current cards in our hand are already sorted, we don't need to perform '4's comparison with '2'. Therefore,
deck = {-1,0,8,4}

hand = {2,3,4}

### Now we pick top card from deck, which is -1. We compare with our current hand and see 4,3,2 all bigger than -1 therefore we put -1 in start
deck = {0,8,4}

hand = {-1,2,3,4}

I hope by now you have got an idea of how we are playing this.

## Run Time O(n<sup>2</sup>)