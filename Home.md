```
Author: franioli
Branch: homework_3
Commit: aad8ac45e91714f9f8836a75b333a71d66b0ae9d
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Homework 3 | Guessing game | Build succeeded | ✅ |
|  |  | Guess 1 out of 1 numbers | ❌ |
|  |  | Guess after some searching | ❌ |

# Encountered errors

<details><summary><b>Homework 3 | Guessing game | Guess 1 out of 1 numbers</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -3,4 +3,4 @@

 Please provide the smallest number: 
 Please provide the largest number: 
 I've generated a number. Try to guess it!
-Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses !
+Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
I've generated a number. Try to guess it!
Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses !

```


--------

</details>


<details><summary><b>Homework 3 | Guessing game | Guess after some searching</b></summary>


**`Status code`** 13

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -5,4 +5,4 @@

 I've generated a number. Try to guess it!
 Please provide the next guess: Your number is too small. Try again!
 Please provide the next guess: Your number is too big. Try again!
-Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses !
+Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: 
Please provide the largest number: 
I've generated a number. Try to guess it!
Please provide the next guess: Your number is too small. Try again!
Please provide the next guess: Your number is too big. Try again!
Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses !

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
