# Zmeyka1
#include <iostream>
#include <Windows.h>
#include <random>
#include <ctime>

using namespace std;

void gotoxy(int x, int y)
{
 COORD pos = { x, y };
 HANDLE output = GetStdHandle(STD_OUTPUT_HANDLE);
 SetConsoleCursorPosition(output, pos);
}

const int WIDTH = 21;
const int HEIGHT = 15;
const int LENGTH_SNAKE = (WIDTH - 3) * (HEIGHT - 2);

const int UP = 0;
const int DOWN = 1;
const int LEFT = 2;
const int RIGHT = 3;

int snake_dir = UP;
bool GameRun = true;

char snake_head = '@';
char snake_body = 'o';
char food = '$';

char map[] =
"####################\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"#                  #\n"
"####################\n";

int snake_x[LENGTH_SNAKE] = { 0 };
int snake_y[LENGTH_SNAKE] = { 0 };
int snake_len = 3;
int score = 0;

random_device rd;
mt19937 gen(rd());
uniform_int_distribution<> dist_w(1, WIDTH - 3);
uniform_int_distribution<> dist_h(1, HEIGHT - 2);

int food_x = dist_w(gen);
int food_y = dist_h(gen);

int main()
{
 snake_x[0] = WIDTH / 2;
 snake_y[0] = HEIGHT / 2;
 snake_x[1] = WIDTH / 2 - 1;
 snake_y[1] = HEIGHT / 2;
 snake_x[2] = WIDTH / 2 - 2;
 snake_y[2] = HEIGHT / 2;
 snake_dir = RIGHT;

 float timing = clock();

 while(GameRun)
 {
  if (GetKeyState('W') & 0x8000 || GetKeyState(VK_UP) & 0x8000)
  {
   if (snake_dir != DOWN)
   {
    snake_dir = UP;
   }
  }
  if (GetKeyState('S') & 0x8000 || GetKeyState(VK_DOWN) & 0x8000)
  {
   if (snake_dir != UP)
   {
    snake_dir = DOWN;
   }
  }
  if (GetKeyState('A') & 0x8000 || GetKeyState(VK_LEFT) & 0x8000)
  {
   if (snake_dir != RIGHT)
   {
    snake_dir = LEFT;
   }
  }
  if (GetKeyState('D') & 0x8000 || GetKeyState(VK_RIGHT) & 0x8000)
  {
   if (snake_dir != LEFT)
   {
    snake_dir = RIGHT;
   }
  }

  if ((clock() - timing) / CLOCKS_PER_SEC >= 0.15)
  {
   timing = clock();

   if ((snake_x[0] == food_x) && (snake_y[0] == food_y))
   {
    snake_len++;
    score += 10;
    food_x = dist_w(gen);
    food_y = dist_h(gen);

    bool food_on_snake;
    do {
     food_on_snake = false;
     for (int i = 0; i < snake_len; i++) {
      if (snake_x[i] == food_x && snake_y[i] == food_y) {
       food_on_snake = true;
       food_x = dist_w(gen);
       food_y = dist_h(gen);
       break;
      }
     }
    } while (food_on_snake);
   }

   for (int i = snake_len - 1; i > 0; --i)
   {
    snake_x[i] = snake_x[i - 1];
    snake_y[i] = snake_y[i - 1];
   }

   if (snake_dir == UP)
   {
    --snake_y[0];
   }
   if (snake_dir == DOWN)
   {
    ++snake_y[0];
   }
   if (snake_dir == LEFT)
   {
    --snake_x[0];
   }
   if (snake_dir == RIGHT)
   {
    ++snake_x[0];
   }

   if (snake_x[0] == 0 || snake_y[0] == 0 || snake_x[0] == WIDTH - 2 || snake_y[0] == HEIGHT - 1)
   {
    GameRun = false;
   }

   for (int i = 1; i < snake_len; i++)
   {
    if (snake_x[0] == snake_x[i] && snake_y[0] == snake_y[i])
    {
     GameRun = false;
    }
   }

   gotoxy(0, 0);

   map[food_y * WIDTH + food_x] = food;

   for (int i = 1; i < snake_len; i++)
   {
    map[snake_y[i] * WIDTH + snake_x[i]] = snake_body;
   }
   map[snake_y[0] * WIDTH + snake_x[0]] = snake_head;

   cout << map;

   gotoxy(0, HEIGHT + 1);
   cout << "Score: " << score << "   ";

   for (int i = 0; i < snake_len; i++)
   {
    map[snake_y[i] * WIDTH + snake_x[i]] = ' ';
   }
  }
 }

 gotoxy(WIDTH/2 - 5, HEIGHT/2);
 if (snake_len == LENGTH_SNAKE)
 {
  cout << "YOU WIN!";
 }
 else
 {
  cout << "GAME OVER!";
 }
 gotoxy(WIDTH/2 - 5, HEIGHT/2 + 1);
 cout << "Score: " << score;
 gotoxy(0, HEIGHT + 2);

 system("pause");
 return 0;
}
