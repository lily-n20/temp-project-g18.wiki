MAIN MENU

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Landing%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Landing%20Screen%20Code.png" alt="Descriptive text about the image" width="300">

LOGIN SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Login%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Login%20Screen%20Code.png" alt="Descriptive text about the image" width="300">

SIGNUP SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Signup%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Signup%20Screen%20Code.png" alt="Descriptive text about the image" width="300">

SCREENING QUESTION #1

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Screen1.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Screen1%20Code.png" alt="Descriptive text about the image" width="300">

SCREENING QUESTION #2

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Screen2.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Screen2%20Code.png" alt="Descriptive text about the image" width="300">

PROFILE SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Profile%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Profile%20Screen%20Code.png" alt="Descriptive text about the image" width="300">

The blocks on the profile screen contain text labels that display user-specific information by using cloud variables retrieved from Firebase RTDB. These labels being 'ChosenGenre', 'LangLearning', and 'Name'. There is an edit name functionality implemented that updates the users name in the Firebase RTDB when saved. There is also an external API call made to a cloud function in these blocks. The API's response is fetched to the 'Simple-List1' on the profile page to display the users given playlist based on the language and genre they have chosen. Error handling is implemented in this block structure as well.

MAIN MENU SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Main%20Menu.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Main%20Menu%20Code.png" alt="Descriptive text about the image" width="300">

In these blocks there is a conditional rating display of the NPS Metric, rating. When the chosen number is randomly generated from 1-5, the 'Group_Rating' is made visible. When the specific star rating is clicked by the user, the block initiates and saves the user rating as a cloud variable to the Firebase RTDB.

LESSONS SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Lesson%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Lesson%20Screen%20Code.png" alt="Descriptive text about the image" width="300">

In these blocks there are three important variables that track the access and completion level of each game. If the user were to try and click on 'Game 3' and the variable for 'Game 1' is still 0 then the user is prompted to complete the first lessons game. If they had completed 'Game 1' but not 'Game 2' the user will be prompted to complete the second lessons game. When the specific lesson group is chosen, the 'Lesson' variable will be set towards that specific lesson (ie. Lesson 1 = 1). This means that inside the lesson, the vocab words, music, and context, will be set for that specific lesson.

MUSIC/LYRICS SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/MusicLyric%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/MusicLyric%20Code.png" alt="Descriptive text about the image" width="300">

In the blocks provided when the screen opens the lesson number variable that is previously stored, the lesson specific actions are performed. The music video url, that is stored inside the Firebase Storage, is retrieved and played in the video player. Using an API Get request, lyric.ovh, the lyrics to the respective video are retrieved. When the response is received, it extracts the lyrics from the JSON object and sets them to un-editable text box for display. Each block handles potential errors from the API request by setting the lyrics to display the error information if the API call fails. The 'artist' and 'title' initialization blocks are set to the respective values ready for use when the call is made.

CONTEXT SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Context%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Context%20Screen%20Code.png" alt="Descriptive text about the image" width="300">

The blocks displayed are the Gemini API calls. Depending on the lesson variable, different calls are made to fetch the cultural context label text. When setting up the API request the URL points to the API endpoint, the headers are set with the JSON content-type, and the body contains JSON parameters to guide the API in returning the requested content. The POST request is then called to request the API with the specified url, headers, and body. This structure is repeated for each lesson.

KEY TERMS SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Key%20Terms%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Key%20Terms%20Code.png" alt="Descriptive text about the image" width="300">

In these blocks of code depending on what the lesson number variable is, the app loads the predefined key terms into the labels for display. The screen also makes another Gemini API, explained in the previous 'Context Screen', call to fetch specific grammar rules related to the lesson. This is intended to provide the user with more information on the language they are learning. 

GAME SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Game%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Game%20Screen%20Code.png" alt="Descriptive text about the image" width="300">

The blocks shown are displaying the game logic and data handling for each lesson. The block initialize variables and set up the game when the screen loads in. When the specific lesson is initialized then the user is given one of the three provided questions. The block runs a loop for the user to input answers for each question. If the answer is correct the next loop runs and updates the 'currentQuestionIndex' variable by 1 which means they answered one question correctly. If the user completes all 5 questions the loop finishes and the variable 'Game1' updates to 1. This allows the user to continue on to the next game.

CONGRATS SCREEN

<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Congrats%20Screen.png" alt="Descriptive text about the image" width="300">
<img src="https://github.com/lily-n20/temp-project-g18/blob/main/samples/Congrats%20Code.png" alt="Descriptive text about the image" width="300">