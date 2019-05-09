## Quiz structure
Each quiz consists of:
- Name
- Description
- Category (QuizCategory)
- Difficulty (QuizDifficulty)
- Questions

## Creating a new quiz
In order to create a new quiz use the following command:  
`quiz register <name_of_your_quiz>`

Your quiz will now be generated and it will have the default difficulty and category. Let's change that:  
`quiz setcategory <name_of_your_quiz> <quiz_category>` (https://github.com/duplxey/NQuiz/wiki/Quiz-categories)  
`quiz setdifficulty <name_of_your_quiz> <quiz_difficulty>` (https://github.com/duplxey/NQuiz/wiki/Quiz-difficulties)

We can also add a fancy description using:  
`quiz setdescription <name_of_your_quiz> <quiz_description>`

Now the only thing left to do is to add a few questions using:  
`quiz addquestion <name_of_your_quiz>`

Our quiz now ready to be played, but we still haven't saved it! Currently the quiz is only loaded in the program's cache and it will be gone once we restart the program. In order to save the quiz we need to run the following command:  
`quiz save <name_of_your_quiz>`  
Quiz is now saved in the /quizzes/ folder.

Congrats, you've just created your first quiz!

## Removing quizzes
If you want to remove a non-saved quiz. You can just use:  
`quiz unregister <quiz_name>`  

In case the quiz has a JSON file in quizzes (is saved) you first need to delete the JSON file using:  
`quiz delete <quiz_name>` and then running the unregister command.

## Sharing quizzes
Once your quiz is saved in the /quizzes/ folder there are 2 ways of how you can share it:
1. You can send the JSON file over to your friends and they need to put it in the same folder in order to load it.  
1. Or you can use a paste tool like pastebin (https://pastebin.com/) and paste the content of your JSON there. Then just send your friend the RAW link. Like this: https://pastebin.com/raw/dhLGhypw. They can now load the quiz using the following command:  
`quiz load <quiz_link>`