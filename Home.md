```
Author: franioli
Branch: homework_3
Commit: 9a1fe409f7f1194543c8f898dde1426fa8d56bc2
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

@@ -1,4 +1,6 @@

 Welcome to the GUESSING GAME!
 I will generate a number and you will guess it!
-Please provide the smallest number: Please provide the largest number: I've generated a number. Try to guess it!
-Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses !
+Please provide the smallest number: 
+Please provide the largest number: 
+I've generated a number. Try to guess it!
+Please provide the next guess: You've done it! You guessed the number 1 in 1 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: Please provide the largest number: I've generated a number. Try to guess it!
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

@@ -1,6 +1,8 @@

 Welcome to the GUESSING GAME!
 I will generate a number and you will guess it!
-Please provide the smallest number: Please provide the largest number: I've generated a number. Try to guess it!
+Please provide the smallest number: 
+Please provide the largest number: 
+I've generated a number. Try to guess it!
 Please provide the next guess: Your number is too small. Try again!
 Please provide the next guess: Your number is too big. Try again!
-Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses !
+Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number: Please provide the largest number: I've generated a number. Try to guess it!
Please provide the next guess: Your number is too small. Try again!
Please provide the next guess: Your number is too big. Try again!
Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses !

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
