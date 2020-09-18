## Bad 
public int x, y, width, height;//variables for the rectangle <br>
public Image planetImage;//variable for the planet&#39;s image<br>
public Rectangle planetRec;//variable for a rectangle to place our image in<br>
Random xstart = new Random();<br>

## Collect, death, 
public int x, y, width, height;//variables for the rectangle<br>
public Image collectImage;//variable for the planet&#39;s image<br>
public Rectangle collectRec;//variable for a rectangle to place our image in<br>
Random xstart = new Random();<br>
Random ystart = new Random();<br>

## HighScores
string name<br>
int score<br>

## good
public int x, y, width, height;//variables for the rectangle<br>
public Image spaceship;//variable for the planet&#39;s image<br>
public Rectangle spaceRec;//variable for a rectangle to place our image in<br>


## change1
public static int level;<br>


## celestial, water, fire, earth
public static int timeLeft;<br>
public static int level; //introduces a public integer called level whih can be used on other forms<br>
Graphics g; //declare a graphics object called g// declare space for an array of 7 objects called planet<br>
bad[] bad = new bad[7];<br>
collect[] collect = new collect[2];<br>
potion[] potion = new potion[2];<br>
death[] death = new death[3];<br>
List<watershoot> missiles = new List<watershoot>();<br>
Random xspeed = new Random();<br>
Random ystart = new Random();<br>
Random ystart2 = new Random();v
good good = new good();<br>
bool left, right, up, down;<br>
string move;<br>
int score, lives;<br>

## Frm Highscores
string binPath = Application.StartupPath + @"\\highscores.txt";<br>
List<HighScores> highScores = new List<HighScores>();<br>

## selectCharacter
public static int variable1;<br>
int clickCounter;<br>

## TypeName
public static string SetValueForText1 = "";<br>

## watershoot
public int x, y, width, height;<br>
public int missileRotated;<br>
public double xSpeed, ySpeed;<br>
public Image missile;//variable for the missile&#39;s image<br>
public Rectangle missileRec;//variable for a rectangle to place our image in<br>
public Matrix matrixMissile;//matrix to enable us to rotate missile in the same angle as the spaceship<br>
Point centreMissile;//centre of missile<br>
