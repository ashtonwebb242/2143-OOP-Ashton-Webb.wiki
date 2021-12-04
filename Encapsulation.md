Encapsulation is an Object Oriented Programming concept that binds together the data and functions that manipulate the data, and that keeps both safe from outside interference and misuse.
 Data encapsulation led to the important OOP concept of data hiding.It can be used to hide both data members and data functions or methods associated with an instantiated class or object.
 
### Example 
Let we want to store information about a game like game id ,participating teams and score function to maintain the current score.Then we can create a game class with parameters gameId, team1,team2,score and methods like displayScore and setScore.In this way we are binding information and referred as encapsulation.

![image](https://user-images.githubusercontent.com/89478222/144726462-bc79468c-cb53-4f7c-ad03-79305c2b450f.png)
```
// c++ program to explain Encapsulation
#include<iostream>
using namespace std;

class Game
{
    public:
        // data hidden from outside world
        int gameId;
        string team1,team2;
        int scoreTeam1,scoreTeam2;

    public:
        // function to set value of score
        void setScore(int s,int t)
        {
            scoreTeam1 = s;
            scoreTeam2 = t;
        }

        // function to return value of score
        int getScoreTeam2()
        {
            return scoreTeam2;
        }
        int getScoreTeam1()
        {
            return scoreTeam1;
        }
};


int main()
{
    Game game1;

    game1.gameId =1;
    game1.team1 ="Barcelona";
    game1.team2 ="Manchester United";

    game1.setScore(1,0);
    cout<<"Score Team 1 :"<<game1.getScoreTeam1();
    cout<<"Score Team 2 :"<<game1.getScoreTeam2();
    return 0;
}
```