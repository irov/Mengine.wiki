------
# Table Of Content
1. ### [Naming Conventions](#naming-conventions-1)
    1. [General Naming Conventions](#general-naming-conventions)
    2. [File Names](#file-names)
    3. [Type Names](#type-names)
    4. [Variable Names](#variable-names)
    5. [Constant Names](#constant-names)
    6. [Function Names](#function-names)
    7. [Namespace Names](#namespace-names)
    8. [Macro Names](#macro-names)
2. ### [Formatting](#formatting-1)
    1. [Visual Studio IDE 2019 Settings](#visual-studio-ide-2019-settings)
    2. [Non Auto Format Cases](#non-auto-format-cases)
3. ### [General For Source Files](#general-for-source-files-1)
    1. [Order of Includes](#order-of-includes)
    2. [Namespaces](#namespaces)
    3. [Functions Definitions](#functions-definitions)
    4. [Separation Rules](#separation-rules)
    5. [Declaration Order](#declaration-order)
4. ### [Header Files](#header-files-1)
    1. [Include Guard](#include-guard)
    2. [Namespaces](#namespaces-1)
    3. [Class Declaration](#class-declaration)
5. ### [Source Files](#source-files-2)
    1. [Order of Includes](#order-of-includes-1)
    2. [Namespaces](#namespaces-2)
6. ### [Comments](#comments-1)
    1. [Variable Comments](#variable-comments)
    2. [Implementation Comments](#implementation-comments)
    3. [Function Argument Comments](#function-argument-comments)
    4. [TODO Comments](#todo-comments)
------
1. # Naming Conventions
    1. ## General Naming Conventions
        1. All names should be written in English.
        2. Use names that describe the purpose or intent of the object
        3. Name lengths should be proportional to the length of the name's scope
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
    4. ## Variable Names
        1. #### Common Variable names
            * Must be in mixed case starting with lower case `camelCase`
            ```c++
            String tableName;
            ```
            * Local variables that store command-line option checks or values may use the `OPTION_` prefix followed by the option name, such as `OPTION_maxfps` or `OPTION_logopenfiles`. This is an exception to camelCase; other local variables still follow the usual naming rule.
                ```c++
                bool OPTION_maxfps = HAS_OPTION( "maxfps" );
                bool OPTION_logopenfiles = HAS_OPTION( "logopenfiles" );
                ```
            * Do not add top-level `const` to local POD value variables, such as integers, floating-point values, or booleans, merely because they are not reassigned. Use the plain value type to avoid unnecessary clutter.
                ```c++
                // bad
                const uint32_t valueCount = static_cast<uint32_t>(_values.size());
                ```
                ```c++
                // good
                uint32_t valueCount = static_cast<uint32_t>(_values.size());
                ```
            * Keep `const` on referenced or pointed-to data when it expresses read-only access. Use `constexpr` for intentional compile-time constants; this rule does not remove constness from interfaces or non-local constants.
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
    5. ## Constant Names
        1. Compile-time constants in function scope must be named like ordinary variables.
            ```c++
            constexpr int32_t daysInAWeek = 7;
            ```
        2. In other scope, must be named with all uppercase using underscore to separate words
            ```c++
            const int32_t MIN_COUNTER = 0;
            static const int32_t MAX_COUNTER = 10;
            ```
    6. ## Function Names
        1. Must be verbs and written in mixed case starting with lower case `camelCase`
        2. Accessors and mutators must be named with prefix `get/set` following by variable name
            ```c++
            class SomeClass
            {
            public:
                void setNumber( int32_t _number );
                int32_t getNumber() const;

            private:
                int32_t m_number;
            }
            ```
        4. Class internal callbacks must be prefixed by single underscore (mvi pattern)
            ```c++
            class SomeClass
            {
            public:
                void initialize();

            protected:
                virtual void _onInitialize();
            };
            ```
        5. Class non virtual protected/private methods must be sufixed by single underscore
            ```c++
            class SomeWindow
            {
            public:
                void setupSomeWindow();

            protected:
                void setupLabels_();
                void setupButtons_();
            };
            ```
    7. ## Namespace Names
        * Start with a capital letter and have a capital letter for each new word, with no underscores `PascalCase`
            ```c++
            namespace Mengine
            {

            };
            ```
    8. ## Macro Names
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
        * Before submitting a change, format the code you changed using the project settings. For focused edits, limit formatting to the changed code and avoid unrelated formatting changes elsewhere in the file. Format an entire file only when the task includes formatting that file.
    2. ## Non Auto Format Cases
        1. Do not add spaces inside `<...>` brackets
            ```c++
            // bad
            typedef Vector< String > VectorExample;
            // good
            typedef Vector<String> VectorExample;
            ```
        2. Write function and method declarations on a single line. Keep the return type, name, complete parameter list, and trailing qualifiers or specifiers such as `const`, `override`, and `= 0` on that line. Do not wrap the parameter list, even for long declarations.
            ```c++
            // bad
            RenderMaterialInterfacePtr getMaterial3( EMaterial _materialId
                , EPrimitiveType _primitiveType
                , uint32_t _textureCount
                , const RenderTextureInterfacePtr * _textures, const DocumentInterfacePtr & _doc );
            ```
            ```c++
            // good
            RenderMaterialInterfacePtr getMaterial3( EMaterial _materialId, EPrimitiveType _primitiveType, uint32_t _textureCount, const RenderTextureInterfacePtr * _textures, const DocumentInterfacePtr & _doc );
            ```
        3. When calling a method through a service access macro, put `->method(...)` on the next line, indented one additional level relative to the statement. Keep the service macro, such as `FILE_SERVICE()`, on the preceding line. Apply this format even when the complete call fits on one line, both for assignments and standalone calls.
            ```c++
            // bad
            const FileGroupInterfacePtr & fileGroup = FILE_SERVICE()->getFileGroup( _fileGroupName );

            // good
            const FileGroupInterfacePtr & fileGroup = FILE_SERVICE()
                ->getFileGroup( _fileGroupName );
            ```
        4. Keep local result variables next to the call that assigns or fills them. Initialize a variable directly from the return value when possible. For output pointer or reference parameters, place the variable declaration immediately before the call, without a blank line, including when the call is inside an `if` condition. Group multiple output declarations directly above the same call.
            ```c++
            // bad
            String utf8;

            if( Helper::get( _value, &utf8 ) == false )
            {
                return false;
            }

            // good
            String utf8;
            if( Helper::get( _value, &utf8 ) == false )
            {
                return false;
            }
            ```
            ```c++
            // bad
            bool successful;

            successful = this->initialize_();

            // good
            bool successful = this->initialize_();
            ```
------
3. # General For Source Files
    1. ## Order of Includes
        1. Include statements must be located at the top of a file only
        2. Include statements should be grouped and sorted in this order:
            ```c++
            #include "Interface/..."
            #include "Interface/..."

            #include "Plugins/..."
            #include "Plugins/..."

            #include "SomeClass.h"
            #include "SomeService.h"

            #include "Engine/..."

            #include "Kernel/..."
            #include "Kernel/..."

            #include "Config/..."

            #include <dependencies>
            ```
        3. Use Mengine headers, types, containers, and helpers instead of their standard library counterparts. Include the appropriate `Config/Std*.h` or `Kernel` header, for example `Config/StdDef.h`, `Config/StdString.h`, `Kernel/Vector.h`, or `Kernel/StringLength.h`.
        4. Direct standard library includes and `std::` usage belong only inside the corresponding Mengine wrappers. If a needed operation is missing, add it to the appropriate wrapper instead of bypassing that layer at a call site.
            ```c++
            #include "Kernel/StringLength.h"

            #include "Config/StdDef.h"

            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                void Label::setText( const Char * _text )
                {
                    size_t length = Helper::stringLength( _text );

                    this->assignText_( _text, length );
                }
                //////////////////////////////////////////////////////////////////////////
            }
            ```
    2. ## Namespaces
        * Use `namespace Mengine` by default
            ```c++
            namespace Mengine
            {

            };
            ```
    3. ## Functions Definitions
        1. Follow the `fast return` rule
            ```c++
            void SomeClass::computeHeavyEquation()
            {
                if( isSomethingWentWrong == true )
                {
                    // fast return
                    return;
                }

                /*
                    ...
                */
            }
            ```
        2. Compare boolean explicitly with `true/false`
            ```c++
            void SomeClass::computeHeavyEquation()
            {
                // boolean explicitly compared with 'true'
                if( isSomethingWentWrong == true )
                {
                    return;
                }

                /*
                    ...
                */
            }
            ```
        3. Add explicit `this` pointer for member function calling
            ```c++
            void SomeClass::computeHeavyEquation()
            {
                this->computeFirstEquation();
                this->computeSecondEquation();
                this->computeThirdEquation();
            }
            ```
        4. Add parent class namespace without `this` pointer for overridden functions calling
            ```c++
            void SomeClass::_onInitialize()
            {
                // 'Super' is only example, use real parent class name instead
                Super::_onInitialize();

                /*
                    ....
                */
            }
            ```
        5. Replace non-tunable magic numbers with named local values. Use `constexpr` for intentional compile-time constants and follow the local value rules in [Variable Names](#variable-names) for other local values.
        6. Move tunable constans to .cpp file scope as *constexpr*
            ```c++
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                // tunable constant in .cpp scope
                constexpr float WINDOW_RELATIVE_WIDTH = 0.3f;
                //////////////////////////////////////////////////////////////////////////
                void Window::setupWindow()
                {
                    // not tunable constant in method scope
                    const Char * clearBtnLabel = "Clear"; 

                    /*
                    ....
                    */
                }
            };
            ```
        7. Move function calls and complex expressions out of function arguments into named local variables. This also applies to short getters and chained calls; use an appropriate reference or pointer when a copy is unnecessary. Logging arguments are an exception: function calls, getters, chained calls, and expressions may be passed directly to logging macros and logger methods.
            ```c++
            void Window::setupWindow()
            {
                // bad
                m_window->setButtonLabel( this->getButtonLabel() );

                // good
                const String & buttonLabel = this->getButtonLabel();
                m_window->setButtonLabel( buttonLabel );
            }
            ```
            * `ConstString::none()` is an exception: pass it directly as a function argument instead of introducing a local variable solely for it.
                ```c++
                // bad
                const ConstString & materialName = ConstString::none();
                material = Helper::makeImageMaterial( m_resourceImage, materialName, EMB_NORMAL, false, false, MENGINE_DOCUMENT_FACTORABLE );
                ```
                ```c++
                // good
                material = Helper::makeImageMaterial( m_resourceImage, ConstString::none(), EMB_NORMAL, false, false, MENGINE_DOCUMENT_FACTORABLE );
                ```
        8. Use only `nullptr` for pointers instead of `NULL`
        9. Define type alias for templates before using of templates only through `typedef` specifier
            ```c++
            //////////////////////////////////////////////////////////////////////////
            typedef Map<String, class SomeClass> MapSomeClasses;
            typedef Vector<class SomeClass> VectorSomeClasses;
            //////////////////////////////////////////////////////////////////////////
            ```
        10. Define alias templates only through the `using` specifier and build them on the existing Mengine types.
            ```c++
            //////////////////////////////////////////////////////////////////////////
            template<class T>
            using VectorOfVectors = Vector<Vector<T>>;
            //////////////////////////////////////////////////////////////////////////
            void someFunc()
            {
                VectorOfVectors<float> values;
            }
            ```
        11. Use `auto` only with local lambdas and in range-based `for` loop
            ```c++
            void someFunc()
            {
                auto someLambda = [](){
                    /*
                        ...
                    */
                };

                for( auto && [key, value] : someMap )
                {

                }
            };
            ```
        12. If func need to return some large object as result pass it as `_out` parameter by const pointer
            ```c++
            void someFunc( VectorLargeData * const _out )
            {
                for( ... )
                {
                    _out->...
                }
            };
            ```
        13. Do not call a function directly in a `return` expression. Store its result in a named local variable, then return that variable. Returning an existing value or a literal does not require another variable.
            ```c++
            bool Resource::initialize()
            {
                bool successful = this->initialize_();

                return successful;
            }
            ```
        14. Split complex conditions into separate checks with early returns. In particular, check operations that can fail sequentially instead of combining their calls with `&&` or `||`.
            ```c++
            bool Resource::load()
            {
                if( this->open_() == false )
                {
                    return false;
                }

                if( this->read_() == false )
                {
                    return false;
                }

                return true;
            }
            ```
        15. Mark an intentionally empty function body with a `//Empty` comment, so that an empty implementation reads as deliberate rather than unfinished. Place it alone in the body, or after the `MENGINE_UNUSED` block when the function has unused arguments. Constructors and destructors are an exception and stay without the comment. A function that returns a meaningful constant is not empty and does not take the comment.
            ```c++
            bool SomeService::_initializeService()
            {
                //Empty

                return true;
            }
            ```
            ```c++
            void SomeClass::_setLocalHide( bool _localHide )
            {
                MENGINE_UNUSED( _localHide );

                //Empty
            }
            ```
        16. In simple low-level containers, express caller preconditions with ordinary `assert` from `Config/StdAssert.h`, including index and capacity bounds. Do not add a second runtime check for the same precondition, persistent error state, or a dependency on heavyweight engine assertion machinery.
            ```c++
            T & operator [] ( size_t _index )
            {
                assert( _index < m_size );

                return m_values[_index];
            }
            ```
            Assertions check programmer contracts and may be disabled in release builds. They do not replace validation of external data or handling of runtime failures. Validate those at the boundary before passing values to code that assumes valid input.
    4. ## Separation Rules
        1. Use separator:
            ```
            //////////////////////////////////////////////////////////////////////////
            ```
        2. Put a separator just before an entity, except for template class definitions and their members (see rule 4 below). In a header containing a single class declaration, separators around that class and its member groups are optional; use blank lines and access specifiers to separate members. Related namespace-scope declarations retain their own separation rules. Related helper declarations may share a separator group (see rule 5 below).
            ```c++
            // SomeClass.h
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                class SomeClass
                {
                public:
                    SomeClass();
                    ~SomeClass();
                };
            };
            ```
            ```c++
            // SomeClass.cpp
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                namespace Detail
                {
                    //////////////////////////////////////////////////////////////////////////
                    static void serviceMethod()
                    {
                    };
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
        3. Wrap typedef/define or related typedefs/defines groups with a separator, except inside template classes or a header's single class declaration (see rule 2 above).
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

                public:
                    static SomeClass * getInstance();
                };
                //////////////////////////////////////////////////////////////////////////
                typedef IntrusivePtr<SomeClass> SomeClassPtr;
                //////////////////////////////////////////////////////////////////////////
            };
            //////////////////////////////////////////////////////////////////////////
            #define SOME_SINGLETON (Mengine::SomeClass::getInstance())
            //////////////////////////////////////////////////////////////////////////
            ```
        4. Do not add separator comments around template class definitions or inside them, including around typedef/define groups and between methods, constructors, or destructors. Separate methods with blank lines and use access specifiers to separate member groups.
            ```c++
            // bad
            //////////////////////////////////////////////////////////////////////////
            template<class T>
            class Example
            {
            public:
                //////////////////////////////////////////////////////////////////////////
                typedef T Value;
                //////////////////////////////////////////////////////////////////////////

            public:
                Example()
                {
                }
                //////////////////////////////////////////////////////////////////////////
                ~Example()
                {
                }
            };
            //////////////////////////////////////////////////////////////////////////
            ```
            ```c++
            // good
            template<class T>
            class Example
            {
            public:
                typedef T Value;

            public:
                Example()
                {
                }

                ~Example()
                {
                }
            };
            ```
        5. In helper headers, related function declarations, especially overloads, may be grouped between separators. A separator is not required between every declaration. Keep separators between non-template function definitions in `.cpp` files.
            ```c++
            // bad
            //////////////////////////////////////////////////////////////////////////
            void stringCopy( Char * const _dst, const Char * _src );
            //////////////////////////////////////////////////////////////////////////
            void stringCopy( WChar * const _dst, const WChar * _src );
            //////////////////////////////////////////////////////////////////////////
            ```
            ```c++
            // good
            //////////////////////////////////////////////////////////////////////////
            void stringCopy( Char * const _dst, const Char * _src );
            void stringCopy( WChar * const _dst, const WChar * _src );
            //////////////////////////////////////////////////////////////////////////
            ```
    5. ## Declaration Order
        * Declare functions, classes, structures, and other entities before their first use.
------
4. # Header Files
    1. ## Include Guard
        ```c++
        #pragma once
        ```
    3. ## Namespaces
        * Use `namespace Helper` in top of parent namespace for class *service functions* declarations
            ```c++
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                typedef IntrusivePtr<class Sprite> SpritePtr;
                //////////////////////////////////////////////////////////////////////////
                namespace Helper
                {
                    //////////////////////////////////////////////////////////////////////////
                    SpritePtr createSpriteFromFile(...);
                    SpritePtr createSpriteFromTexture(...);
                    //////////////////////////////////////////////////////////////////////////
                };
                //////////////////////////////////////////////////////////////////////////
                class Sprite
                {
                    /*
                        ...
                    */
                };
            };
             ```
    4. ## Class Declaration
        1. Should be declared in a header file where the name of the files match the name of the class
        2. All declarations should be in this order:
            * `constructors`
            * `destructor`
            * `setters|getters` methods
            * `initializing` methods
            * `public` virtual/non-virtual methods (class interface)
            * `protected` virtual/non-virtual methods
            * `private` virtual/non-virtual methods
            * `attributes`
        2. Class must contains constructor/destructor declarations without `= default` or `= delete`
        3. Keep non-template function implementations in `.cpp` files. Templates and functions explicitly intended to be inline may be defined in headers; do not make a function inline merely to avoid placing its implementation in a source file.
        4. Visibility modifier should be used like *separator* for class member groups
            ```c++
            class SomeClass
            {
            public:
                SomeClass();
                ~SomeClass();

            public:
                void setNumber( int32_t _number );
                int32_t getNumber() const;

            public:
                void initialize();

            protected:
                virtual void _onInitialize();

            private:
                int32_t m_number;
            };
            ```
        5. One header - one class declaration
        6. Declare interface contract methods as pure virtual functions (`= 0`). Do not provide default implementations or failure stubs in an interface; concrete implementations handle supported behavior and unsupported operations.
            ```c++
            class ReaderInterface
                : public Mixin
            {
            public:
                virtual bool read( void * const _buffer, size_t _size ) = 0;
            };
            ```
        7. Keep shared behavior behind the appropriate interfaces. Isolate platform-specific implementations instead of spreading substantial conditional compilation through shared code.
        8. Keep state and operations in the component responsible for them. A component that consumes an abstraction should not manage its internal implementation details.
------
5. # Source Files
    1. ## Order of Includes
        * The first `#include` must contains related header file of this source file
        * The rest is exactly the same as in [General For Source Files](#general-for-source-files-1)
    2. ## Namespaces
        * Put implementation helpers used only within a source file in `namespace Detail` near the top of the enclosing namespace. All functions in `Detail` must be `static`.
        * Keep these helpers in the existing `.cpp` file. Prefer a named `Detail` function over a local lambda for implementation logic that does not need to capture local state. Lambdas remain appropriate where a callback or capture is needed.
        * Before adding a helper or a separate file, check whether an existing helper or the current implementation file already provides the right place for the operation.
            ```c++
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                namespace Detail
                {
                    //////////////////////////////////////////////////////////////////////////
                    static bool isValidSize( size_t _size )
                    {
                        bool valid = _size != 0;

                        return valid;
                    }
                    //////////////////////////////////////////////////////////////////////////
                }
                //////////////////////////////////////////////////////////////////////////
            }
            ```
------
6. # Comments
    1. ## Variable Comments
        * In general the actual name of the variable should be descriptive enough to give a good idea of what the variable is used for
    2. ## Implementation Comments
        * Explain non-obvious reasons, constraints, or tradeoffs when the code alone does not convey them. Do not add comments that merely repeat an operation, a declaration, or an obvious condition.
        * Keep the standard separators described in [Separation Rules](#separation-rules); they are part of the code layout.
    3. ## Function Argument Comments
        * When the meaning of a function argument is nonobvious, consider one of the following remedies:
            1. If the argument is a literal constant, and the same constant is used in multiple function calls in a way that tacitly assumes they're the same, you should use a named constant
            2. For functions that have several configuration options, consider defining a single struct to hold all the options, and pass an instance of that
            3. Follow the argument rules in [Functions Definitions](#functions-definitions) and use meaningful variable names instead of comments explaining nested expressions.
    4. ## TODO Comments
        1. Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect
        2. TODOs should include the string TODO in all caps
        3. TODOs must followed by the name, bug ID, jira task or other identifier of the person or issue with the best context about the problem referenced by the TODO
        ```
        // TODO(Jira task) some 'to do' description.
        ```
------