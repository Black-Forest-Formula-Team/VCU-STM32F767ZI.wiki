## Setup STM32CubeIDE

The text editor must be configured in such a way that a tab is replaced with three spaces
```C++
**TODO**
```
--------------

Warnings must be treated like errors.
```C++
**TODO**
```
--------------

The text editor must be configured in such a way that a tab is replaced with three spaces
```C++
**TODO**
```
--------------


## General coding conventions

Source code has to be written in English.
This applies, for examples, comments, variables and function
names.
```C++
// User has to enter the max. value
int32_t s32MaxUserValue;
// Check against limits
bool bIsMaxValue(int32_t s32EnteredValue);
```
--------------

Rather use a self explanatory name than a comment which describes the use/function of the variable/function
```C++
// incorrect
int32_t s32Foo(const uint8_t* cpu8Data); // Send data via CAN bus

// correct
int32_t s32CAN_SendData(const uint8_t* cpu8Data); 
```
--------------

Formal parameters that are only used for reading within a function are
to be passed with the keyword const. Use const as often as possible.
```C++
void vFoo(const psTime_t const cpsTime, 
    const uint8_t cu8Size /*, ...*/);  
```
--------------

const variables should be used instead of defines if possible. 
Of course his cannot be used to specify the array size, a define should be used there.
```C++
// incorrect
#define CAN_TX_ADDRESS 123u
uint8_t au8CAN_RX_BUFFER[8u];

// correct
#define CAN_RX_BUFFER_SIZE 8u
const uint32_t cu32CANTxAddress = 123u;  
uint8_t au8CAN_RX_BUFFER[CAN_RX_BUFFER_SIZE];
```
--------------

Do not use blocking programming outside a thread, only exception is a blocking programming with timeout.
```C++
// incorrect
while(!bIsButtonPressed())
{
   //...
}

// okay 
const uint32_t cu32TicksUntilTimeout= 0xFFFu; 
const uint32_t cu32TicksTimeout= HAL_GetTick() + cu32TicksUntilTimeout; 

while((cu32TicksTimeout > HAL_GetTick()) && (false == bIsButtonPressed()))
{
   //...
}
```
--------------


## Code format

The opening {and closing} curly bracket always begins in a new one
Row.
```C++
// incorrect
void vSayHello(void){
    std::cout << "Hello World!" << std::endl;
}  

// correct
void vSayHello(void)
{
    std::cout << "Hello World!" << std::endl;
} 
```
--------------

Only one variable/constant has to be declared/defined per line.
```C++
// incorrect
uint32_t u32Val1 = 0u, u32Val2 = 0u; 

// correct
uint32_t u32Val1 = 0u; 
uint32_t u32Val2 = 0u; 
```
--------------


## Global variables

Global project variables must be defined in a c file (f.e. globals.c).
Better use modul global variables with setter and getter methods for better debuggability.
```C++
//globals.c
volatile uint32_t u32CycleCounter; 

//better
volatile static uint32_t u32CycleCounter; 

uint32_t u32GetCycleCounter(void)
{
   return u32CylceCounter; 
}

void u32SetCycleCounter(const uint32_t cu32CycleCounter)
{
    u32CycleCounter = cu32CycleCounter;
}
```
--------------

The use of variables with global project or module validity is permitted
minimize. The key word is to prevent unwanted optimizations
volatile to use.
```C++
// may be optimized
uint32_t u32CycleCounter; 

// correct
volatile uint32_t u32ActiveThread; 
volatile static uint32_t u32CurrentBuffer; 
```
--------------


## Logical expressions

Every logical expression must be bracketed. Implicit assumption of operator priorities should be avoided.
```C++
// incorrect
if(NULL != pu8Data && NULL != pu8Buffer)   
{
    //...
}
 
// correct
if((NULL != pu8Data) && (NULL != pu8Buffer))   
{
    //...
}
```
--------------

Inequality or equality are to be checked in such a way that the constant is on the left side of the operator.
```C++
//correct
if(NULL != pu8Data)
if(nullptr != pu8Data)
if(0u != u32ElementSize)
```
--------------

There must be no implicit knowledge of
the operator priority and the
associativity are assumed.
Expressions with different
Operators are to be bracketed.
```C++
// okay 
if(bIsPressed && (u8Count > 10u))
if((true == bIsPressed) && (u8Count > 10u))

// not okay
if(true == bIsPressed && u8Count > 10u)
```
--------------

Signed and unsigned variables / constants are not allowed in a
Statement / condition to be used.
```C++
// incorrect
if(s32Val < u32Val)
{
    //...
}
```
--------------


## Naming conventions

The short identifier is to be used as a prefix for variable names.\\
| int        | unsigned     | float     | other     |
| :---       | :---         | :---      | :---      |
|int8_t s8   | uint8_t u8   | f32_t f32 | bool b    |
|int16_t s16 | uint16_t u16 | f64_t f64 | unknown x |  
|int32_t s32 | uint32_t u32 | f96_t f96 |           |
|int64_t s64 | uint64_t u64 |           |           |
```C++
int8_t s8Val = 0; 
int32_t s32Val = 0; 
uint8_t u8Val = 0u; 
uint32_t u32Val = 0u; 
f32_t f32Val = 0.0f; 
bool bIsInitialized = false;
```
--------------

A **c** must be placed in front of constants. For pointers is **p** and for arrays is
to put an **a** in front of the prefix. A void pointer is a **pv** as a complete prefix
to be placed in front (special role, no void variable possible)
```C++
const uint32_t cu32Val = 314u; 
uint8_t* pu8Data = NULL; 
void* pvGeneric = NULL; 
uint8_t au8Buffer[BUFFER_SIZE]; 
```
--------------

long constants are with an **L**, unsigned constants with a **U** and unsigned
long constants must be terminated with a **UL**.
```C++
uint8_t u8State = 0u; 
uint64_t u64MaxVal = 0UL;
int64_t s32MaxVal = 0L;
```
--------------

Variables of complex data types enum, union, struct, bitfield are saved as
Prefixed:
| Complex data type prefix|
| :---                    |
|enum e                   |
|union u                  |
|struct s                 |
|bitfields bf             |
```C++
enum States eStates = Start; 
union Converter uConverter; 
struct Time sTime; 
struct Bitfield bfRegister; 

// better
eStates_t eStates = Start; 
uConvert_t uConverter; 
sTime_t sTime; 
bfBitfield_t bfRegister; 
```
--------------

Pointers to put a **p** in front of the prefix.
```C++
uint8_t* pu8Data = &u8Val; 
uint8_t** ppu8Data = &pu8Data; 
```
--------------

Your own type definitions (typedef) must be followed by a _t as a postfix.
```C++
typedef float f32_t; 
typedef double f64_t; 
```
--------------

Self-explanatory function names are to be used. The function name
broken down as follows:
{Short code return value}{module name}_{verb}{other
specifying words}.
```C++
int32_t s32CAN_SendBuffer(const uint8_t* const cpu8Buffer); 
```
--------------


#defines are capitalized.
```C++
#define CAN_BUFFER_SIZE 10u 
```
--------------

For each complex data type declare a typedef and a typedef for a pointer to it.
```C++
// correct
typedef struct
{
    //...
}sGenericRingbuffer_t; 
typedef sGenericRingbuffer_t* psGenericRingbuffer_t;
```
--------------

A typdef should always be used for function pointers.
```C++
typedef f64_t* (*pf64_ptf_t)(void); 
//...
pf64_ptf_t xptf = pf64DoStuff;
```
--------------


## Sanity

Implicit casts (casts by compiler) during assignments are to be avoided! Just use explicit casts to show that this is intentional.
```C++
int32_t s32Val = u32Val; 
uint16_t u16Val = u32Val; 

// correct
int32_t s32Val = static_cast<int32_t>(u32Val);
uint16_t u16Val = static_cast<uint16_t>(u32Val);
```
--------------

Pointers must be initialized with NULL before they are used for the first time, provided that the
Pointer is not assigned a valid address in an initial definition.
```C++
// incorrect
uint8_t* pu8Data; 

// correct
uint8_t* pu8Data = NULL; 
uint8_t* pu8Buffer = nullptr; 
```
--------------

After a free / delete, the pointer must also be set to NULL/nullptr in order to then use it again as
to be marked as invalid. For auto this is not possible and not mendatory.
```C++
uint8_t* pu8Buffer = nullptr; 
pu8Buffer = new uint8_t[SIZE]; 
delete[] pu8Buffer; 
pu8Buffer = nullptr; 

auto pxBuffer = = new uint32_t[SIZE]; 
delete[] pxBuffer;
pxBuffer = nullptr; 

uint8_t* pu8Buffer = NULL; 
pu8Buffer = (uint8_t*) malloc(sizeof(uint8_t)*SIZE); 
free(pu8Buffer); 
pu8Buffer = NULL; 
```
--------------

The bit-oriented operators (>> and <<) must not be used on signed variables
be applied.
```C++
// incorrect
int32_t s32Val = 10; 
s32Val = s32Val << 10u; 
```
--------------

When declaring an enumeration, the first element has to be initialized with the start value
even if it is 0 (default).
Better use enum class then enum (C++)!
```C++
typedef enum class FSMStates
{
    Z1 = 0, 
    Z2, 
    //...
}eFSMStates_t; 
typedef eFSMStates_t* peFSMStates_t; 
```
--------------

Structures must never be passed by value.
Otherwise they will require too much memory on the stack.
```C++
// incorrect 
void vPassingByCopy(const sTime_t csTime);

// correct
void vPassingByReference(const psTime_t const cpsTime);
```
--------------

Functions that are only used within a module (c-file) are available as
static (encapsulation principle) to be declared in the C file.
```C++
static void vLocalDispatcher(const uint8_t cu8Event); 
```
--------------

If pointers are passed to a function, they are at the beginning of the
function to check != NULL (sanity check) and it is correct
implement error handling.
```C++
int32_t s32CAN_SendBuffer(const uint8_t* const cpu8Data)
{
    int32_t s32ErrorHandle = CAN_ERROR; 
    
    if(nullptr != cpu8Data) // if(NULL != cpu8Data)
    {
        //...
        s32ErrorHandle = CAN_OKAY;
    }
    
    return s32ErrorHandle; 
}
```
--------------



## Prohibited

break is only allowed in switch / case control structures. Do not use fallthrough without good documentation!
```C++
// okay 
switch(eEvent)
{
    case Event1: 
        //...
        break; 
    default: 
        break; 
}

// not okay
while(1)
{
    if(HAL_PIN_SET == HAL_GPIO_ReadPin(/*...*/))
    {
        break; 
    }
}
```
--------------

Jumps with goto are not allowed. Accordingly, labels are except for
switch / case control structures not necessary.
```C++
goto Label1; //not okay  
```
--------------

Omitting parts of the loop body using continue is not permitted.
```C++
//not okay
while (iStatus < 10)
{
    iStatus = GetStatus();
    
    if (iStatus == 4)
    {
        continue; // not okay
    }
    // other statements
}  
```
--------------


