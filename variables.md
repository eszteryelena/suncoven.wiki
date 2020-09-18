## Bad 
public int x, y, width, height;//variables for the rectangle
public Image planetImage;//variable for the planet&#39;s image
public Rectangle planetRec;//variable for a rectangle to place our image in
Random xstart = new Random();<br>

## Collect, death, 
public int x, y, width, height;//variables for the rectangle
public Image collectImage;//variable for the planet&#39;s image
public Rectangle collectRec;//variable for a rectangle to place our image in
Random xstart = new Random();
Random ystart = new Random();<br>

## HighScores
string name
int score
good
public int x, y, width, height;//variables for the rectangle
public Image spaceship;//variable for the planet&#39;s image
public Rectangle spaceRec;//variable for a rectangle to place our image in


## change1
public static int level;


## celestial, water, fire, earth
public static int timeLeft;
public static int level; //introduces a public integer called level whih can be used on other forms
Graphics g; //declare a graphics object called g// declare space for an array of 7 objects called planet
bad[] bad = new bad[7];
collect[] collect = new collect[2];
potion[] potion = new potion[2];
death[] death = new death[3];
List<watershoot> missiles = new List<watershoot>();
Random xspeed = new Random();
Random ystart = new Random();
Random ystart2 = new Random();
good good = new good();
bool left, right, up, down;
string move;
int score, lives;

## Frm Highscores
string binPath = Application.StartupPath + @"\\highscores.txt";
List<HighScores> highScores = new List<HighScores>();

## selectCharacter
public static int variable1;
int clickCounter;

## TypeName
public static string SetValueForText1 = "";

## watershoot
public int x, y, width, height;
public int missileRotated;
public double xSpeed, ySpeed;
public Image missile;//variable for the missile&#39;s image
public Rectangle missileRec;//variable for a rectangle to place our image in
public Matrix matrixMissile;//matrix to enable us to rotate missile in the same angle as the spaceship
Point centreMissile;//centre of missile
