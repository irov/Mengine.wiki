------
1. # Naming Conventions
    1. ## General Naming Conventions
        1. All names should be written in English.
        2. Use names that describe the purpose or intent of the object
        3. Names descriptiveness should be proportional to the name's scope of visibility
        4. Optimize for readability using names that would be clear even to people on a different team
        5. Minimize the use of abbreviations that would likely be unknown to someone outside your project
        6. As a rule of thumb, an abbreviation is probably OK if it's listed in Wikipedia
        7. Do not abbreviate by deleting letters within a word
        8. Do not worry about saving horizontal space as it is far more important to make your code immediately understandable by a new reader
    2. ## File Names
        1. #### Source Files
            * Start with a capital letter and have a capital letter for each new word, with no underscores `PascalCase`
            * Header files should have the extension `.h`
            * Source files should have the extension `.cpp`
                ```
                MyUsefulClass.h
                MyUsefulClass.cpp
                ```
        2. #### Other Files
            * Should be all lowercase with underscores between words `snake_case`
            * Can be exceptions like `CMakeLists.txt` etc
                ```
                downloads.bat
                build_depends_msvc16_debug.bat
                CMakeLists.txt
                README.md
                ```
    3. ## Type Names
        1. Start with a capital letter and have a capital letter for each new word, with no underscores `PascalCase`
        2. The names of all types — *classes, structs, type aliases*, and *template parameters* — have the same naming convention.
            ```c++
            class SomeClass;
            struct SomeStruct;
            typedef TypedefSomeClass SomeClass;
            ```
        3. Type *enum* must be named with a leading `E`
            ```c++
            enum class EHotSpotEventFlag;
            ```
        4. Type *struct* that _describe_ the data in themselves must be named with `Desc` postfix
            ```c++
            struct FontDesc
            {
                ConstString fontName;
                uint32_t fontSize;
                Color fontColor;
            };
            ```
    3. ## Variable Names
        1. #### Common Variable names
            * Must be in mixed case starting with lower case `camelCase`
            ```c++
            String tableName;
            ```
        2. #### Class Data Members
            * Prefix `m_` for non-static members
            * Prefix `s_` for static nonconstant members
                ```c++
                class SomeClass
                {
                public:
                    static const int32_t MAX_COUNTER;

                private:
                    static int32_t s_staticCounter;

                private:
                    int32_t m_someCounter;
                };
                ```
        2. #### Struct Data Members
            * Must be named like ordinary nonmember variables
        3. #### Function Arguments
            * Must be prefixed by single underscore
                ```c++
                int32_t setNumber( int32_t _number );
                ```
    4. ## Constant Names
        1. In function scope, must be named with a leading `k`
            ```c++
            const int32_t kDaysInAWeek = 7;
            ```
        2. In other scope, must be named with all uppercase using underscore to separate words
            ```c++
            const int32_t MIN_COUNTER = 0;
            static const int32_t MAX_COUNTER = 10;
            ```
    5. ## Function Names
        1. Must be verbs and written in mixed case starting with lower case `camelCase`
        2. Accessors and mutators must be named with prefix `get/set` following by variable name
            ```c++
            class SomeClass
            {
            public:
                int32_t setNumber( int32_t _number );
                void getNumber() const;

            private:
                int32_t m_number;
            }
            ```
        4. Class internal callbacks must be prefixed by single underscore
            ```c++
            class SomeClass
            {
            public:
                void initialize();

            protected:
                virtual void _onInitialize();
            };
            ```
    6. ## Namespace Names
        * Start with a capital letter and have a capital letter for each new word, with no underscores `PascalCase`
            ```c++
            namespace Mengine
            {

            };
            ```
    7. ## Macro Names
        * They should be named with all capitals and underscores
            ```c++
            #define ROUND(x) ...
            #define PI_ROUNDED 3.0
            #define MY_MACRO_THAT_SCARES_SMALL_CHILDREN_AND_ADULTS
            ```
------
2. # Formatting
    1. ## Visual Studio IDE 2019 Settings
        * [Download](https://github.com/irov/Mengine/tree/master/contributing/codestyle) environment settings, or copy from Mengine folder
        * Import in `Tools` -> `Import and Export Settings...`
        * Before merger request, please, do `Ctrl + A` -> `Alt + R` in your modified files for auto format purpose
    2. ## Non Auto Format Cases
        1. Do not add spaces inside `<...>` brackets
            ```c++
            typedef Vector< String > VectorExample; // bad
            typedef Vector<String> VectorExample; // good
            ```
------
3. # Header Files
    1. ## Include Guard
        ```c++
        #pragma once
        ```
    2. ## Order of Includes
        1. Include statements must be located at the top of a file only
        2. Include statements should be sorted and grouped
            ```c++
            #include "Kernel/Map.h"
            #include "Kernel/Vector.h"

            #include "Interface/ResourceServiceInterface.h"

            #include "Plugins/ImGUIPlugin/ImGUIInterface.h"
            #include "Plugins/JSONPlugin/JSONInterface.h"

            #include "GOAP/ChainInterface.h"
            ```
    3. ## Namespaces
        * Use `namespace Mengine by default
        ```c++
        namespace Mengine
        {

        };
        ```
    4. ## Classes Declaration
        1. Should be declared in a header file where the name of the files match the name of the class
        2. All definitions should reside in source files
        3. Visibility modifiers should be in this order: `public`, `protected`, `private` top down, with line feed between
            ```c++
            class SomeClass
            {
            public:

            protected:

            private:
            };
            ```
        4. Visibility modifier should be used like *separator* for class member groups
            ```c++
            class SomeClass
            {
            public:
                SomeClass();
                ~SomeClass();

            public:
                int32_t setNumber( int32_t _number );
                void getNumber() const;

            public:
                void initialize();

            protected:
                virtual _onIntialize();

            private:
                int32_t m_number;
            };
            ```
    5. ## Entities Separation Rules
        1. Use separator:
            ```
            //////////////////////////////////////////////////////////////////////////
            ```
        1. Insert a separator only where two entities are in contact
            ```c++
            namespace Mengine
            {
                class SomeClass1
                {

                };
                //////////////////////////////////////////////////////////////////////////
                class SomeClass1
                {

                };
            };
            ```
        2. Wrap typedef with a separator, or related typedefs groups.
            ```c++
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                typedef Map<String, class SomeClass> MapSomeClasses;
                typedef Vector<class SomeClass> VectorSomeClasses;
                //////////////////////////////////////////////////////////////////////////
                class SomeClass
                    : public Factorable
                {
                public:
                    SomeClass();
                    ~SomeClass() override;
                };
                //////////////////////////////////////////////////////////////////////////
                typedef IntrusivePtr<SomeClass> SomeClassPtr;
                //////////////////////////////////////////////////////////////////////////
            };
            ```
    6. ## Definitions.h
        1. Contains shared `struct`, `typedef`, `#define` between classes
        2. Header filename must be prefixed by *shared* name, like `ShifterDefinitions.h`
------
4. # Source Files
    1. ## Order of Includes
        * The first #include must contains related header file of this source file
        * The rest is exactly the same as in [Header Files](#order-of-includes)
    2. ## Namespaces
        * Main namespace is exactly the same as in [Header Files](#namespaces)
        * Use `namespace Detail` it top of parent namespace for *service entities/functions* which don't go beyond class definition
        ```c++
        namespace Mengine
        {
            //////////////////////////////////////////////////////////////////////////
            namespace Detail
            {
                
            };
            //////////////////////////////////////////////////////////////////////////
        };
        ```
    3. ## Functions Definitions
        1. Follow the `fast return` rule
        2. Compare boolean explicitly with `true/false`
        3. Add explicit `this` pointer for member function calling
            ```c++
            void computeHeavyEquation()
            {
                if( isSomethingWentWrong == true ) // boolean explicitly compared with 'true'
                {
                    return; // fast
                }

                this->computeFirstEquation();
                this->computeSecondEquation();
                this->computeThirdEquation();
            }
            ```
        4. Add parent class namespace without `this` pointer for overridden functions calling
            ```c++
            void _onIntialize()
            {
                Parent::_onIntialize(); // 'Parent' is only example, use real parent class name instead

                /*
                    ....
                */
            }
            ```
        5. Use local constants for all not tunable *magic* numbers
        6. Move tunable constans to .cpp file scope as *static*
            ```c++
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                static const float WINDOW_RELATIVE_WIDTH = 0.3f; // tunable constant
                //////////////////////////////////////////////////////////////////////////
                void Window::setupWindow()
                {
                    const Char * clearBtnLabel = "Clear"; // not tunable constant

                    /*
                    ....
                */
                }
                //////////////////////////////////////////////////////////////////////////
            };
            ```
    5. ## Separation Rules
        1. Use separator:
            ```
            //////////////////////////////////////////////////////////////////////////
            ```
        2. Wrap all objects with a separator.
            ```c++
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                namespace Detail
                {
                    
                };
                //////////////////////////////////////////////////////////////////////////
                SomeClass::SomeClass()
                {
                };
                //////////////////////////////////////////////////////////////////////////
                SomeClass::~SomeClass()
                {

                };
                //////////////////////////////////////////////////////////////////////////
            };
            ```
------
5. # Comments
    1. ## Variable Comments
        * In general the actual name of the variable should be descriptive enough to give a good idea of what the variable is used for
    2. ## Implementation Comments
        * In your implementation you should have comments in tricky, non-obvious, interesting, or important parts of your code
    3. ## Function Argument Comments
        * When the meaning of a function argument is nonobvious, consider one of the following remedies:
            1. If the argument is a literal constant, and the same constant is used in multiple function calls in a way that tacitly assumes they're the same, you should use a named constant
            2. For functions that have several configuration options, consider defining a single struct to hold all the options, and pass an instance of that
            3. Replace large or complex nested expressions with named variables
    4. ## TODO Comments
        1. Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect
        2. TODOs should include the string TODO in all caps
        3. TODOs must followed by the name, bug ID, jira task or other identifier of the person or issue with the best context about the problem referenced by the TODO
        ```
        // TODO(Jira task) change this to use relations.
        ```
------