
# C# - Coding Style 

## 1. General Guidelines
### 1.1 Naming Conventions

* All names must be long enough to fully describe usage, short enough to allow readability. 
* One-letter or two letter variables are only permitted in very short scopes.
```php
YES:	for(int someIndex = 0; someIndex < 10; someIndex++ )
NO:		for(int i = 0; i < 10; i++ )
```

* However, clear single-letter use is permitted in shorter cases:
```php
YES:	foreach(char c in "STRING")
```
* If a variable name is made out of two or more words, use the more specific one first.
```php
YES:	TeamIndex
NO:		IndexTeam 
```
* If a variable is a boolean, use the positive condition, to avoid double negation.
```php
YES:	IsOpen
NO:		IsClosed (this would lead to !IsClosed)
```
* CamelCase, pascalCase and under_scores will be used only in the following cases:

What | How
---|---
Classes and Namespaces|__*ClassName*__
Interfaces|__I*InterfaceName*__
Public Members and all Methods|__*PublicMember*__
Private Members (not Methods)|__m_type*PrivateMember*__
Public Static Members|__*StaticMember*__
PrivateStatic Members|__s_type*PrivateMember*__
Public/Private Const Members|__*STATIC_MEMBER*__
Local Variables|__*localVariable*__


* If one of the words is an acronym, only the first letter should be capitalized, to avoid confusion.
```php
YES:	GuiLabel
NO:		GUILabel
```
* Specific cases:
  * Interfaces get the "I" prefix without exception 
  * Singletons get the "Manager" suffix without exception	
  * Base classes get the "Base" suffix, but it is not enforced
  * Extension classes get the "Extension" suffix without exception
		
### 1.2 Type Conventions 

* If possible, declare ALL members at the top of the class or of the function.
* Private members need to have the "m_type" prefix, as follows :

|What|How|
|---|---|
|int,long,etc|__m_nMember__|
|float,double,etc|__m_fMember__|
|string|__m_strMember__|
|bool|__m_bMember__ or __m_isMember__|
|vectors (2D/3D)|__m_vecMember__|
|arrays, lists, all Collections|__m_arrMember__|
|textures (2D/3D)|__m_texMember__|
|Objects|__m_objMember__ or __m_member__|

		
* Architecture specific types are highly discouraged (uint, int16, int64, etc.), unless dealing with bit-sensitive code.
```php
YES:	int x, char y;
NO:		int32 x, uint8 y;
```
		
* Never ever use __var__, even if it's extremely clear what you're using it for.
```php
YES:	int x = 16;
NO:		var x = 16;
```
		
* Numbers have specific sufixes. use them in all cases, and always use the number separator ('.') even if it's not required.

|What|How|
|---|---|
|int|__10__|
|float|__10.0f__|
|double|__10.0d__ (never 10.0)|
|decimal|__10.0m__|	
	
* Always use short-hand value types  (int, string, bool) instead of their long-form counterparts (Integer, String, Float, etc.) for simple declarations.
```php
YES:	string a = "a";
NO:		String a = "a";
```
* If possible, Always use long-form  (Integer, String, Boolean, etc.) to call static memebers.
```php
YES:	Float.MaxValue;
NO:		float.MaxValue;
```

* Always join type and pointer, reference, or array symbols. 
```php
YES: 	int* x, int[] y, int[,] z, int& w;
NO:		int *x, int []y;
```		
	
###1.3 Brackets

* Brackets go on the next line for all scope declarations, including namespaces, classes, functions, if-while-for blocks, etc.  [This is called the Allman style] 
```php
YES:		class Class
			{
				public Function(bool var )
				{
					if ( var == true )
					{
					}
				}
			}
			
NOT:		class Class {
				public Function(bool var ) {
					if (var == true) {} 
				}
			}
```
	
* Always use brackets, even for single-liners. For example, use 
```php
YES:		if ( a == true )
			{
				DoSomething();
			}
		
NOT:		if ( a == true ) 
				DoSomething()
```			
* 		If the code looks clearer for it, you can use single-liners on the same line :
```php
	if ( a == true ) DoSomething();
	if ( b == true ) DoSomethingElse();
	// Use sparingly!			
```
		
* Notable Exceptions
 + "{}" - Place the empty brackets on the same line as the calling scope.
```php
	try 
	{
		DoSomething();
	} 
	catch(Exception e) {};
```					
 +  inline object declarations - If it fits on the same line, you can have the brackets close. If not, use the Allman notation. 
```php
YES:	Object obj = new Object() { SomeMember = "Value", SomeOther = "Value" };
OR:		Object obj = new Object()
		{
			SomeMember = "Value",
			SomeOther = "Value"
		}
NOT:	Object obj = new Object() { SomeMember = "Value", 
								SomeOther = "Value"};
OR any other combination
```
	
###1.4 Whitespace

* Always use empty white lines after class declarations, functions and group logical calls together. For example:
```php
class Class
{
	public int Index;
	
	private int m_nNumber;
	private float m_fFloat;
	
	public Init(int _number, float _float);
	{
		base.Init();

        m_nNumber = _number;
        m_fFloat = _float;

		InitSomething();
		InitSomethingElse();
		AndSomeMoreInit();
		

	}
}
```		
* When in doubt, insert a whiteline. Better to have more than less.
		
* Use spaces between calls, operators, members and if-while-for calls. For example, use
```php
YES:	int a = b;
		if ( a == b )
		{
		}
NO:		if(a == b)
```
	
* Do not use spaces between method calls. For example, use 
```cpp
YES:	DoSomething(a, b, c, d); 
NO:		DoSomething ( a, b, c, d);
```		
		
* Never use more than two consecutive white lines. Use #regions for readability
* When in doubt, insert a space. Better to have more than less.
	
###1.5 Misc

* Extending and implementing classes/interfaces is written on the same line, with the base class ALWAYS THE FIRST. For example, use:
```php
class MyClass : ClassBase, ISomeInterface
```
	
* Extending constructors can skip lines if there are too many parameters to fit. For example, use:
```
	public MyClass() : 
		base( x, y, z, t)
```		
	
##2. Coding 
###2.1 Logical and comparison

* Avoid do-while if at all possible.
	
* Always use ternary ifs for assignment. For example, use:
```php
YES:	string title = showTitle ? input.Title : input.Id;
NO:		string title = input.Id;
		if ( showTitle == true )
		{
			title = intput.Id;
		}
```		
	
* Use chained ternary ifs, but make sure code can be read. For example, use:
```php
YES:	string a = (b < 0) ? "WARNING" :
				   (b > 0) ? "ERROR" :
							 "SUCCESS";
NO:		string a = (b < 0) ? "WARNING" : (b > 0) ? "ERROR" : "SUCCESS";
```		
		
* Always use the null-coalescing operator instead of a ternary if.For example, use:
```php
YES:	string title = input.Title ?? input.Id;
NO:		string title = (input.Title == null) ? input.Id : input.Title;
```
* Always compare to true, even if you compare bools. For example, use:
```php
YES:	if ( a == true )
NO:		if ( a );
```		
		
### 2.2 Namespaces
	
* Sort namespace and imports in in alphabetical order 
```php
using System;
using Xamarin.Forms;
```		
* Remove unused namespaces;	

## 3. Organising Code

### 3.1 Basic Class Structure
	
* Follow this structure unless there's a very good reason not to:
```php
class MyClass
{
	#region Members
	// consts 
	private static const CONSTANT;
	...
		
	// statics
	private static int s_nStatic;
	...
	
	// publics
	public bool IsOpened;
	
	// privates
	private string m_strName;
	#endregion
	
	#region Public Methods 
	public MyClass()
	{
	}
	#endregion
	
	#region Private Methods 
	private string DoSomething()
	{
	}
	#endregion
}
```		
* never declare variables inbetween methods or functions 
* always group variables by type and/or functionality
		
###	3.2 Nesting
	
* Nest enums and classes inside other classes if there is no need for outside access
* Never declare two classes in the same file, unless one of them nests the other OR all of them are extension classes.
* Never use two or more namespaces in the same file.

###	3.3 Constructors 
	
* Follow this structure unless there's a very good reason not to:
```php
public MyClass(int _number, string _title) : base()
{
	m_nNumber = _number;
	m_strTitle = _title;
}
```
