Welcome to the ICG_project_A wiki, which is developed by Group 3! 
# Game Introduction
## Let's start the game!
At the beginning of the game, you must choose one of three different difficulties to challenge, and the three different difficulties correspond to the different sizes of cars you will control.
## Try to get as many points as possible!
In this parking game, in addition to the most basic parking system, we also added a score system to make the playing experience more interesting!  
Try to get as many points as possible before reaching the target parking grid!!!
## Complete the game and check your final points!
If you want to complete the game, you have to park the car into the corresponding parking grid!   
After complete, you can check your total points and decide to restart the game or quit the game.
  
_Editor:王律涵_
# Entity Design
## 1. Car
### Set Car
Initially, there are 4 cars in the game. Three for choosing difficulty, and one for roadblock.  
Car -> body -> wheels*4  
Add **CarEntity(Script)**, **PointEntity(Script)**, **Rigidbody2D** on Car.  
Add **Polygon Collider 2D** on body.  
Add **Box Collider 2D** on wheels, and tag wheels as **wheel** for parking detection.
### Basic Control
The following code allows the player to control the car using the keyboard.  
_Note: If it is a car for roadblock, you need to change **up, down, left and right** to **W,S,A,D**, and emergency braking from **M** to **K**._

```
void FixedUpdate(){
        if (Input.GetKey(KeyCode.UpArrow)){
            if (!ParkingGameScene.choose){
                Debug.Log("You have to choose the difficulty before start!!!");
            }
            else{
                m_Velocity = Mathf.Min(maxVelocity, m_Velocity + Time.fixedDeltaTime * accerlation);
            }
        }
        if (Input.GetKey(KeyCode.DownArrow)){
            if (!ParkingGameScene.choose){
                Debug.Log("You have to choose the difficulty before start!!!");
            }
            else{
                m_Velocity = Mathf.Max((float)(-maxVelocity * 0.5), m_Velocity - Time.fixedDeltaTime * deceleration);
            }
        }
        if (Input.GetKey( KeyCode.M)){
            if (!ParkingGameScene.choose){
                Debug.Log("You have to choose the difficulty before start!!!");
            }
            else{
                m_Velocity = Mathf.Max(0, m_Velocity - Time.fixedDeltaTime * deceleration);
            }
        }
        m_DeltaMovement = m_Velocity * Time.fixedDeltaTime;
        if (Input.GetKey(KeyCode.LeftArrow)){
            if (!ParkingGameScene.choose){
                Debug.Log("You have to choose the difficulty before start!!!");
            }
            else{
                   m_FrontWheelAngle = Mathf.Clamp(m_FrontWheelAngle + Time.fixedDeltaTime * turnAngularVelocity, -WHEEL_ANGLE_LIMIT, WHEEL_ANGLE_LIMIT);
                   UpdateWheels();
                }
        }
        if (Input.GetKey(KeyCode.RightArrow)){
            if (!ParkingGameScene.choose){
                Debug.Log("You have to choose the difficulty before start!!!");
            }
            else{
                   m_FrontWheelAngle = Mathf.Clamp(m_FrontWheelAngle - Time.fixedDeltaTime * turnAngularVelocity, -WHEEL_ANGLE_LIMIT, WHEEL_ANGLE_LIMIT);
                   UpdateWheels();
                }
        }
        this.transform.Rotate(0f, 0f, 1 / carLength * Mathf.Tan(Mathf.Deg2Rad * m_FrontWheelAngle) * m_DeltaMovement * Mathf.Rad2Deg);
        this.transform.Translate(Vector3.right * m_DeltaMovement);
    }  
```
## 2. Obstacle
All of the objerct which will become obstacle to the car will turn red whlie get collision with the car and turn back to it's original color while the car leave.  
Straight space ->  line*2.  
Horizontal space -> line*2.  
Block -> roadblock*5.  
Add **Obstacle Entity(Script)**, **Box Collider 2D**,**Rigidbody 2D** on roadblock.      
Add **Obstacle Entity(Script)**, **Box Collider 2D** on line.  
 ```
SpriteRenderer m_TargetRenderer;
    Color origin = new Color();
    void Start()
    {
        m_TargetRenderer = this.GetComponent<SpriteRenderer>();
        origin = m_TargetRenderer.color;
    }
    void OnCollisionEnter2D(Collision2D collision)
    {
        
        m_TargetRenderer.color = Color.red;
    }
    void OnCollisionExit2D(Collision2D collision)
    {
        m_TargetRenderer.color = origin;
    }
```
## 3. Barrel
There are four barrels separated around the scene, if you eat a barrel you can add 10 points into your score,and the barrel will disappear.  
Add **Check Point(Script)**, **Box Collider 2D** on barrel*4.  
Add **CarEntity(Script)**, **PointEntity(Script)**, **Rigidbody2D** on Car.  
```
public class CheckPoint : MonoBehaviour
{
    // Start is called before the first frame update
    private void OnTriggerEnter2D(Collider2D other)
    {
        GameObject.Destroy(this.gameObject);
    }
    
}
```
## 4. Parking Grid
There are two types of parking spaces: one for scoring and one for completing the game.
### Scoring Parking Grid
Straight space -> entrance, line*2.  
Add **Box Entity(Script)**, **Box Collider 2D** on straight space.  
Add **Entrance Entity(Script)**, **Box Collider 2D** on entrance.  
Add **Obstacle Entity(Script)**, **Box Collider 2D** on line.  
  
**Box Entity(Script)** is below to detect if all of wheels enter the parking grid.  
_Note: Must cooperate with **Entrance Entity(Script)** to judge whether the car is completely parked in the parking space perfectly._  
```
[SerializeField] SpriteRenderer[] m_Renderders = new SpriteRenderer[3];
private int wheel_count = 0;
static public bool parking_success = false;
void Update(){
    if (wheel_count == 4 && EntranceEntity.leave){
        parking_success = true;
        foreach (SpriteRenderer r in m_Renderders){
            r.color = Color.green;
        }
    }
    else if (wheel_count >= 1){
        parking_success = false;
        foreach (SpriteRenderer r in m_Renderders){
            r.color = Color.white;
        }
    }
}

void OnTriggerEnter2D(Collider2D coll){
    if (coll.tag == "wheel"){
        wheel_count++;
    }
}
void OnTriggerExit2D(Collider2D coll){
        if (coll.tag == "wheel"){
        wheel_count--;
    }
}
```
**Entrance Entity(Script)** is below to detect if the wheel leave the entrance.  
_Note: Must cooperate with **Box Entity(Script)** to judge whether the car is completely parked in the parking space perfectly._  
```
static public bool leave = false;
private void OnTriggerExit2D(Collider2D other){
    if(other.tag == "wheel"){
        leave = true;
    }
}
private void OnTriggerStay2D(Collider2D other){
    if (other.tag == "wheel"){
        leave = false;
    }
}
```
### Final Parking Grid
Space_difficulty -> entrance, line*2.  
Add **Parking Grid Entity_difficulty(Script)**, **Box Collider 2D** on straight space.  
Add **Entrance Entity(Script)**, **Box Collider 2D** on entrance.  
Add **Obstacle Entity(Script)**, **Box Collider 2D** on line.
  
**Parking Grid Entity_difficulty(Script)** is very similar to **Box Entity(Script)**, except that it will complete the game after parking the car.  
## 5. Difficulty 
You have to choose the difficulty before starting the game.  
We create the **Parking Game Scene(Script)** below to judge and remember which difficulty the player chooses.
```
public CarEntity Easy;
public CarEntity Normal;
public CarEntity Hard;
static public CarEntity Follow;
static public bool isEasy = false;
static public bool isNormal = false;
static public bool isHard = false;
static public bool choose = false;

void Start(){
    Debug.Log("Welcome to the parking game, please choose the difficulty to challenge!");
    Debug.Log("E for Easy; N for Normal; H for Hard");
}

void Update(){
    if (!choose){
        if (Input.GetKey(KeyCode.E)){
            Debug.Log("Now, start the Easy mode.");
            Debug.Log("Your score is start from 100!");
            GameObject.Destroy(Normal.gameObject);
            GameObject.Destroy(Hard.gameObject);

            Follow = Easy;
            choose = true;
            isEasy = true;
        }
        else if (Input.GetKey(KeyCode.N)){
            Debug.Log("Now, start the Normal mode.");
            Debug.Log("Your score is start from 120!");
            GameObject.Destroy(Easy.gameObject);
            GameObject.Destroy(Hard.gameObject);

            Follow = Normal;
            choose = true;
            isNormal = true;
        }
        else if (Input.GetKey(KeyCode.H)){
            Debug.Log("Now, start the Hard mode.");
            Debug.Log("Your score is start from 150!");
            GameObject.Destroy(Normal.gameObject);
            GameObject.Destroy(Easy.gameObject);

            Follow = Hard;
            choose = true;
            isHard = true;
        }
    }
}
```
## 6. Tracing Camera
We edit **Tracing Camera Entity(Script)** to set the tracing camera on the car which the player decide to control after choosing the difficulty.
```
public CarEntity targetObject;
public float MOVING_THRESHOLD = 5f;
bool start = false;

Camera m_Camera;
float m_OrthographicSize;

void LateUpdate(){
        targetObject = ParkingGameScene.Follow;

        if (targetObject != null){
            if (!start){
                m_Camera = this.GetComponent<Camera>();
                m_OrthographicSize = m_Camera.orthographicSize;
                start = true;
            }
            Vector2 deltaPos = this.transform.position - targetObject.transform.position;

            if (deltaPos.magnitude > MOVING_THRESHOLD) {
                deltaPos.Normalize();
                Vector2 newPosition = new Vector2(targetObject.transform.position.x, targetObject.transform.position.y) + deltaPos * MOVING_THRESHOLD;
                this.transform.position = new Vector3(newPosition.x, newPosition.y, this.transform.position.z);
            }
            m_Camera.orthographicSize = m_OrthographicSize + targetObject.Velocity * 0.2f;
    }
}
```
## 7. User Interface
We create **Canvas** at Hierarchy and that's a scene above the playing mode.  
Which means before you start playing, you first will see the beginning scene with **two button:PLAY,QUIT**, and there is always a current score on the left hand side below.    
After you push **PLAY** button and you can get start, however if you push **QUIT**, it will call **Finish function** to exit the game.    
If your score minus to 0, you go to **GameOver** scene with **two button:Restart, Quit**.    
If you push **Restart** button, it will return to beginning scene.    
And finally if you completely park your car into right parking space, you will go to complete scene with **two button:Restart, Quit**.  
GameStart -> GameTitle,PLAY button,QUIT button  
GameOver -> GameOverTitle,Restart button,QUIT button  
GameComplete -> GameCompleteTitle,Restart button,QUIT button  
Add **Parking Scene Entity(Script)** on Game Object.  
Add **all button and title** to **Parking Scene Entity(Script)**  
```
    public GameObject GameTitle;
    public GameObject GameOverTitle;
    public GameObject GameCompleteTitle;
    public GameObject PlayButton;
    public bool IsPlaying = false;
    public static ParkingGameScene Instance;
    static public bool choose = false;
    public GameObject RestartButton;
    public GameObject QuitButton;
    
    void Start()
    {
        Instance = this;
        GameTitle.SetActive(true);
        GameOverTitle.SetActive(false);
        GameCompleteTitle.SetActive(false);
        RestartButton.SetActive(false);
        Debug.Log("Welcome to the parking game, please choose the difficulty to challenge!");
        Debug.Log("E for Easy; N for Normal; H for Hard");

    }
    public void GameStart()
    {
        IsPlaying = true;
        GameTitle.SetActive(false);
        PlayButton.SetActive(false);
        QuitButton.SetActive(false);
        
    }
    public void GameOver()
    {
        IsPlaying = false;
        GameOverTitle.SetActive(true);
        RestartButton.SetActive(true);
        QuitButton.SetActive(true);
    }
    public void GameComplete()
    {
        IsPlaying = false;
        GameCompleteTitle.SetActive(true);
        RestartButton.SetActive(true);
        QuitButton.SetActive(true);
    }
    public void RestartGame()
    {
        Application.LoadLevel(Application.loadedLevel);
    }
    public void QuitGame()
    {
        Finish();
    }
    
    void Finish()
    {
        Debug.Log("Try again!");
        UnityEditor.EditorApplication.isPlaying = false;
    }
    void Update()
    {
        if (!choose && IsPlaying == true)
        {
            if (Input.GetKey(KeyCode.E))
            {
                Debug.Log("Now, start the Easy mode.");
                Debug.Log("Your score is start from 100!");
                GameObject.Destroy(Normal.gameObject);
                GameObject.Destroy(Hard.gameObject);

                Follow = Easy;
                choose = true;
                isEasy = true;
            }

            else if (Input.GetKey(KeyCode.N))
            {
                Debug.Log("Now, start the Normal mode.");
                Debug.Log("Your score is start from 120!");
                GameObject.Destroy(Easy.gameObject);
                GameObject.Destroy(Hard.gameObject);

                Follow = Normal;
                choose = true;
                isNormal = true;
            }

            else if (Input.GetKey(KeyCode.H))
            {
                Debug.Log("Now, start the Hard mode.");
                Debug.Log("Your score is start from 150!");
                GameObject.Destroy(Normal.gameObject);
                GameObject.Destroy(Easy.gameObject);

                Follow = Hard;
                choose = true;
                isHard = true;
            }
        }
        
    }
```
**Gameover** while your score becomes zero
```
private void OnCollisionEnter2D(Collision2D collision)
    {
        point -= 10;
        ScoreText.text = "Score: " + point;
        if (point == 0)
        {
            ScoreText.text = "Score: " + point;
            ParkingGameScene.Instance.GameOver();
        }
    }
```
**GameComplete** while you parking in the right parking space
```
void Update()
    {
        if (wheel_count == 4 && EntranceEntity.leave)
        {
            if (once)
            {
                Debug.Log("Congratulation! You complete the game!");
                Debug.Log("Your final point now is " + PointEntity.point + "!!!");
                ParkingGameScene.Instance.GameComplete();
                foreach (SpriteRenderer r in m_Renderders)
                {
                    r.color = Color.yellow;
                }
                once = false;
            }
```
# Works Assignment
## Works for 王律涵
* Cars choosen for different difficulty 
* Different parking spaces coresponding to different difficulty.
* Detection on the parking spaces whether you completely parking in the right position.
* Tracing camera traces on corresponding car.
## Works for 張奕棠
* User Interface( Beginning , GameOver, GameComplete Scene)
* Score Board
* Parking lot beautification

