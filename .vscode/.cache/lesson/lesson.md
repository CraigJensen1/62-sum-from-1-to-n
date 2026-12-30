# Lesson: 62: Sum from 1 to N

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a recursive C# method that returns the sum of the numbers from 1 to n.

## Concepts

Recursion with a return value, the stopping condition, using the result of the inner call, and int.Parse().

## Instructions (step by step)

Lesson: Sum from 1 to N. The student writes a recursive C# method that returns the sum of the numbers from 1 to n.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Think small. Ask: if someone already told you the sum from 1 to 4, how would you get the sum from 1 to 5? That is the whole idea. Recap recursion from assignment 61.
3. The stop. Ask for which n the answer is known without any work. Stopping at 1 or at 0 are both fine.
4. The method. New idea: the method returns a value that is built from what the inner call returns. Show the letters example. The student writes SumToN without a loop and without printing in it.
5. Main. The student asks for n, calls the method and shows the sum. A yellow warning about a possible null value after Console.ReadLine is fine for now.
6. Trace it. Have the student write down the calls for n = 3 on paper and what each one gives back.
7. Test it. Have the student try 5, 1, 10 (55) and 0. A negative number never reaches the stop: the student adds a check. Very large numbers cause a stack overflow, which is normal for recursion.
8. Explain it. Ask the student, in their own words, what each call waits for, and what it gives back.

Common mistakes: no stopping condition, calling the method and ignoring what it returns, passing on n unchanged, using a loop, printing in the method, a stop that gives back 0 when n is 1.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Trace the calls for a small number on paper, down to the stop and back up again. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Find the stop**
   Student must show: The method returns the answer directly for the smallest number.
3. **Return the sum**
   Student must show: SumToN calls itself with a smaller number and uses what comes back, without a loop.
4. **Show the result**
   Student must show: Main asks for a number and shows the sum, and a negative number does not crash the program.
5. **Trace and test**
   Student must show: The student traced a small number by hand, and the program gave right sums for at least three numbers.
6. **Explain it**
   Student must show: The student explains in their own words what each call waits for, and what it gives back.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 35 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### A recursive method that returns a value

```csharp
static int CountLetterA(string text)
{
    if (text == "") return 0;
    int here = text[0] == 'a' ? 1 : 0;
    return here + CountLetterA(text.Substring(1));
}
```

### Using the result

```csharp
int found = CountLetterA("banana");
Console.WriteLine(found);
```

### The rest of a text

```csharp
string word = "train";
Console.WriteLine(word.Substring(1));
Console.WriteLine("".Length);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
