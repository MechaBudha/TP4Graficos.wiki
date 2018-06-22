This library serves the functionality of keeping a 10-entry scoreboard, including an int size score and a 3 char name for every position.

On Ver 0.0.1 only, before using any function, the 'Init()' function must be called, just once. All other versions have no need or availability of this function.

Functions:

void Init() Initializes the scoreboard;

bool RecordCurrentScore(int score, char name[3]) If the score provided is better than the worst, it will be saved in it's proper position and 'true' will be returned, otherwise 'false' is returned.

void GetMaxScore(int& score, char* name[3]) Returns by references and pointers the score and name of the top recorded score.

bool GetPlayerPositionByScore(int score, int& position) Finds the position belonging to the provided score, if one-s not found it will return 'false'. If found it will return 'true' and save in the 'position' variable the score's position.

bool GetPlayerPositionByName(char name[3], int& position) Serves the same purpose as the previous function, but searches by name instead of score.

bool GetPositionScore(int position, int&score, char* name[3]) returns 'true' and the score and name of a position in the scoreboard. If the position entered is lesser than 1, or bigger than 10 it will return 'false' instead.

int GetScoreBoardSize() Returns the size of the scoreboard.