Examples use fictional component names alongside Mengine's common types, macros, and helpers.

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
    6. [Objective-C and Objective-C++](#objective-c-and-objective-c)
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
            enum class EConnectionState;
            ```
        4. Type *struct* that _describe_ the data in themselves must be named with `Desc` postfix
            ```c++
            struct PageDesc
            {
                uint32_t width;
                uint32_t height;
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
            * Keep `const` on referenced or pointed-to data when it expresses read-only access. Use `constexpr` only when compile-time evaluation is required, such as an array bound or a non-type template argument. A literal initializer alone does not justify `constexpr`; use plain local values for runtime operations. This rule does not remove constness from interfaces or non-local constants.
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
            constexpr uint32_t bufferSize = 128;
            Char buffer[bufferSize];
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

            }
            ```
    8. ## Macro Names
        * They should be named with all capitals and underscores
            ```c++
            #define DEFAULT_PORT 8080
            #define MAX_CLIENTS 16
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
            typedef Vector< String > VectorLabels;
            // good
            typedef Vector<String> VectorLabels;
            ```
        2. Write function and method declarations on a single line. Keep the return type, name, complete parameter list, and trailing qualifiers or specifiers such as `const`, `override`, and `= 0` on that line. Do not wrap the parameter list, even for long declarations.
            ```c++
            // bad
            bool formatRecord( const Record & _record
                , Char * const _buffer
                , size_t _capacity
                , size_t * const _size );
            ```
            ```c++
            // good
            bool formatRecord( const Record & _record, Char * const _buffer, size_t _capacity, size_t * const _size );
            ```
        3. When calling a method through a service access macro, put `->method(...)` on the next line, indented one additional level relative to the statement. Keep the service macro, such as `FILE_SERVICE()`, on the preceding line. Apply this format even when the complete call fits on one line, both for assignments and standalone calls.
            ```c++
            // bad
            const Record & record = RECORD_SERVICE()->getRecord( _key );

            // good
            const Record & record = RECORD_SERVICE()
                ->getRecord( _key );
            ```
        4. Keep local result variables next to the call that assigns or fills them. Initialize a variable directly from the return value when possible. For output pointer or reference parameters, place the variable declaration immediately before the call, without a blank line, including when the call is inside an `if` condition. Group multiple output declarations directly above the same call. Treat the return value and output parameters as results of the same call. Leave one blank line after the call before a separate check or use of those results.
            ```c++
            // bad
            int32_t value;

            if( _reader->read( &value ) == false )
            {
                return false;
            }

            // good
            int32_t value;
            if( _reader->read( &value ) == false )
            {
                return false;
            }
            ```
            ```c++
            size_t size;
            const Char * text = _reader->getText( &size );

            if( text == nullptr )
            {
                return nullptr;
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
        2. Group and sort includes by layer in the following order.
            ```c++
            #include "Interface/..."

            #include "Plugins/..."

            #include "Report.h"

            #include "Engine/..."

            #include "Kernel/..."

            #include "Config/..."

            #include <zlib.h>
            ```
        3. Use Mengine's wrappers for standard library types and operations. Include the corresponding `Config/Std*.h` or `Kernel` header.
        4. Use direct standard library includes and `std::` names only inside the corresponding Mengine wrappers. Add missing operations to the appropriate wrapper.
            ```c++
            #include "Note.h"

            #include "Kernel/StringLength.h"

            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                void Note::setTitle( const Char * _title )
                {
                    size_t length = Helper::stringLength( _title );

                    this->assignTitle_( _title, length );
                }
                //////////////////////////////////////////////////////////////////////////
            }
            ```
    2. ## Namespaces
        * Use `namespace Mengine` by default.
            ```c++
            namespace Mengine
            {

            }
            ```
    3. ## Functions Definitions
        1. Follow the `negative if` / `fast return` approach: check conditions that rule out further work first and return immediately. Keep the main path after these guards. Avoid wrapping the remaining function body in a positive condition or combining independent checks into a temporary boolean that is only returned.
            ```c++
            void Task::run()
            {
                if( this->isReady() == false )
                {
                    return;
                }

                this->execute_();
            }
            ```
        2. Compare boolean explicitly with `true/false`
            ```c++
            void Task::resume()
            {
                if( m_paused == false )
                {
                    return;
                }

                this->finishPause_();
            }
            ```
        3. Add explicit `this` pointer for member function calling
            ```c++
            void ReportWriter::write()
            {
                this->writeHeader_();
                this->writeRows_();
                this->writeFooter_();
            }
            ```
        4. Qualify calls to overridden base class methods with the base class name.
            ```c++
            void CsvWriter::_onOpen()
            {
                Writer::_onOpen();

                this->writeHeader_();
            }
            ```
        5. Replace non-tunable magic numbers with named local values. Use `constexpr` only when compile-time evaluation is required; otherwise follow the local value rules in [Variable Names](#variable-names).
        6. Move tunable constants to `.cpp` file scope as `const` values. Use `constexpr` when compile-time evaluation is required.
            ```c++
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                const uint32_t DEFAULT_BATCH_SIZE = 64;
                //////////////////////////////////////////////////////////////////////////
                void RecordWriter::write()
                {
                    const Char * lineEnding = "\n";

                    this->writeBatches_( DEFAULT_BATCH_SIZE, lineEnding );
                }
                //////////////////////////////////////////////////////////////////////////
            }
            ```
        7. Move function calls and complex expressions out of function arguments into named local variables. This also applies to short getters and chained calls; use an appropriate reference or pointer when a copy is unnecessary. Evaluate calls that produce a `for-each` collection or array into named local variables when the result is not already available for inspection through a local variable or member. Keep standard iteration views of an existing container, such as `values()`, `entrySet()` and `keySet()`, directly in the loop expression.
            ```c++
            void RecordWriter::writeHeader()
            {
                // bad
                m_output->writeCount( this->getRecordCount() );

                // good
                uint32_t recordCount = this->getRecordCount();

                m_output->writeCount( recordCount );
            }
            ```
            * Calls that return or simply wrap a constant may appear directly as arguments. The expression already conveys the value being passed, including any wrapper used to represent it.
            * Logging calls and macros are an exception: pass calls, getters, and expressions directly in their arguments when the result is used only by that log statement. Do not introduce a local variable solely for logging; keep a local when its value is checked, reused, or must be evaluated separately for correctness.
                ```java
                // bad
                String reason = error.getMessage();
                Logger.error(TAG, "Cannot read file (%s)"
                    , reason
                );

                // good
                Logger.error(TAG, "Cannot read file (%s)"
                    , error.getMessage()
                );
                ```
            * Smart pointer accessors such as `get()` and `Get()` may be used directly as arguments when they only return the stored pointer without changing ownership or state. Do not introduce a local variable solely to pass that pointer once; keep a local when the pointer is checked or reused. This exception does not apply to operations such as `Detach()` or `ReleaseAndGetAddressOf()` that change ownership or state.
            * Single-use callback adapters may be created directly in registration or asynchronous API arguments when the API retains the callback before returning. For COM callbacks, pass `Microsoft::WRL::Callback<Handler>( lambda ).Get()` directly; keep a local adapter when it is checked or reused.
            * Pass literal enum values and combinations of constant flags directly as arguments. Do not introduce a local variable solely to pass such a value once; keep a local when its value is modified, checked, or reused.
            * Singleton message receivers in Objective-C and Objective-C++ are another exception; see [Objective-C and Objective-C++](#objective-c-and-objective-c).
        8. Use only `nullptr` for pointers instead of `NULL`
        9. Define type alias for templates before using of templates only through `typedef` specifier
            ```c++
            //////////////////////////////////////////////////////////////////////////
            typedef Vector<class Record> VectorRecords;
            typedef Map<ConstString, int32_t> MapScores;
            //////////////////////////////////////////////////////////////////////////
            ```
        10. Define alias templates with `using` and build them on the existing Mengine types.
            ```c++
            //////////////////////////////////////////////////////////////////////////
            template<class T>
            using VectorOfVectors = Vector<Vector<T>>;
            //////////////////////////////////////////////////////////////////////////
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
            void RecordReader::readAll( VectorRecords * const _records )
            {
                Record record;
                while( this->readOne_( &record ) == true )
                {
                    _records->push_back( record );
                }
            }
            ```
        13. Return boolean operation results through an explicit negative guard: check `== false`, return `false` in its own block, then return `true`. For Objective-C `BOOL` results, check `== NO`. Do not store a boolean result solely to return it; separate return statements let a debugger distinguish failure from success. Compact boolean forwarding is appropriate only in performance-critical paths that require it. For other result types, do not call a function directly in a `return` expression: store its result in a named local variable, then return that variable. Returning an existing value or a literal does not require another variable.
            ```c++
            bool ReportReader::initialize()
            {
                if( this->initialize_() == false )
                {
                    return false;
                }

                return true;
            }
            ```
        14. Split independent conditions into separate guards with early returns, even for two simple state checks. When success requires several conditions, check each negative condition separately and return success after all guards. Give each guard its own block so a debugger breakpoint can identify which condition caused the exit. Preserve evaluation order and short-circuit behavior. In particular, check operations that can fail sequentially instead of combining their calls with `&&` or `||`.
            ```c++
            bool ReportReader::load()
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
            ```c++
            // bad
            bool ArchiveWriter::canClose() const
            {
                return m_open == true && m_pendingWrites == 0;
            }

            // good
            bool ArchiveWriter::canClose() const
            {
                if( m_open == false )
                {
                    return false;
                }

                if( m_pendingWrites != 0 )
                {
                    return false;
                }

                return true;
            }
            ```
        15. Mark an intentionally empty function body with `//Empty`. Place it alone in the body or after the `MENGINE_UNUSED` calls for unused arguments. Constructors, destructors, and functions that return a meaningful constant need no marker.
            ```c++
            void FileWatcher::_onStart()
            {
                //Empty
            }
            ```
            ```c++
            void FileWatcher::_onError( int32_t _error )
            {
                MENGINE_UNUSED( _error );

                //Empty
            }
            ```
        16. In simple low-level containers, express caller preconditions such as index and capacity bounds with ordinary `assert`. In Mengine, include `Config/StdAssert.h`. Do not add a second runtime check for the same precondition, persistent error state, or a dependency on heavyweight assertion machinery.
            ```c++
            T & operator [] ( size_t _index )
            {
                assert( _index < m_size );

                return m_values[_index];
            }
            ```
            Assertions check programmer contracts and may be disabled in release builds. They do not replace validation of external data or handling of runtime failures. Validate those at the boundary before passing values to code that assumes valid input.
        17. In Java, qualify unqualified static method calls with the class name, including calls within the declaring class. Preserve calls already qualified through `this` or an object reference.
        18. Keep exception handlers scoped to the operations they handle. When forming a message, handle JSON serialization errors separately and dispatch the completed message outside that `try` block.
        19. Finish an asynchronous operation that owns a completion callback exactly once on every path. Report failure or cancellation when a guard rejects a request, a request is superseded, or a dependency shuts down. Keep the "in progress" state inside the operation object and clear it in `complete`. Assert on a second completion. In Mengine's Android code, the operation object is `MengineOperation`.
            ```java
            // bad
            if (client.isConnected() == false) {
                return;
            }

            // good
            if (client.isConnected() == false) {
                operation.complete(false);

                return;
            }
            ```
        20. Assign a function result directly to a field when the result is used only for that assignment. Use a local variable when the result needs a separate check, is reused, or must be evaluated separately to preserve behavior.
            ```java
            m_exportEnabled = config.optBoolean("enable_export", false);
            ```
        21. In Java, always write lambda bodies as blocks enclosed in braces, including single-statement lambdas. Use an explicit `return` when the lambda returns a value.
            ```java
            MengineUtils.performOnMainThread(() -> {
                this.refreshStatus();
            });
            ```
    4. ## Separation Rules
        1. Use separator:
            ```
            //////////////////////////////////////////////////////////////////////////
            ```
        2. Put a separator just before an entity, except for template class definitions (see rule 4 below), entities inside class or struct definitions (see rule 6 below), and a header containing only one class (see rule 7 below). Related helper declarations may share a separator group (see rule 5 below).
            ```c++
            // SomeClass.h
            namespace Mengine
            {
                class SomeClass
                {
                public:
                    SomeClass();
                    ~SomeClass();
                };
            }
            ```
            ```c++
            // SomeClass.cpp
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                SomeClass::SomeClass()
                {
                }
                //////////////////////////////////////////////////////////////////////////
                SomeClass::~SomeClass()
                {
                }
                //////////////////////////////////////////////////////////////////////////
            }
            ```
        3. Wrap typedef/define or related typedefs/defines groups with a separator, except inside class or struct definitions.
            ```c++
            namespace Mengine
            {
                //////////////////////////////////////////////////////////////////////////
                typedef Vector<uint32_t> VectorRecordIds;
                typedef Vector<double> VectorRecordWeights;
                //////////////////////////////////////////////////////////////////////////
            }
            //////////////////////////////////////////////////////////////////////////
            #define DEFAULT_RETRY_COUNT 3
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
            void copyText( Char * const _destination, const Char * _source );
            //////////////////////////////////////////////////////////////////////////
            void copyText( WChar * const _destination, const WChar * _source );
            //////////////////////////////////////////////////////////////////////////
            ```
            ```c++
            // good
            //////////////////////////////////////////////////////////////////////////
            void copyText( Char * const _destination, const Char * _source );
            void copyText( WChar * const _destination, const WChar * _source );
            //////////////////////////////////////////////////////////////////////////
            ```
        6. Do not add separator comments inside class or struct definitions, including around nested types, typedef/define groups, member declarations, or inline member definitions. Separate member groups with blank lines and access specifiers.
        7. Separators before and after a class are optional when a header declares exactly one class and no other entities alongside it. Includes, header guards, and the enclosing namespace do not count as additional entities. Use the usual separators when the header also declares other classes, structs, enums, aliases, free functions, or namespace-level definitions.
    5. ## Declaration Order
        * Declare functions, classes, structures, and other entities before their first use.
    6. ## Objective-C and Objective-C++
        * Keep class references such as `NSDictionary.class` directly in method and function arguments. Do not introduce a local `Class` variable solely to hold a class reference. Dynamic class lookup through `NSClassFromString` still follows the function-result rules.
        * Call a method directly on a singleton accessor such as `sharedInstance`. Do not introduce a local variable solely to hold the singleton for one message send. This is an exception to the rule for extracting chained calls into local variables.
            ```objective-c
            // bad
            ReportStore * store = [ReportStore sharedInstance];
            [store saveReport:_report];

            // good
            [[ReportStore sharedInstance] saveReport:_report];
            ```
        * This exception applies to the message receiver. Method arguments and returned results still follow the general rules in [Functions Definitions](#functions-definitions).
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
                class Report;
                //////////////////////////////////////////////////////////////////////////
                namespace Helper
                {
                    //////////////////////////////////////////////////////////////////////////
                    void printReport( const Report & _report );
                    void writeReport( const Report & _report, const Char * _path );
                    //////////////////////////////////////////////////////////////////////////
                }
                //////////////////////////////////////////////////////////////////////////
                class Report
                {
                public:
                    Report();
                    ~Report();
                };
                //////////////////////////////////////////////////////////////////////////
            }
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
            {
            public:
                virtual ~ReaderInterface();

            public:
                virtual bool read( void * const _buffer, size_t _size ) = 0;
            };
            ```
        7. Keep shared behavior behind the appropriate interfaces. Isolate platform-specific implementations instead of spreading substantial conditional compilation through shared code.
        8. Keep state and operations in the component responsible for them. A component that consumes an abstraction should not manage its internal implementation details.
        9. For services derived from `ServiceBase`, override `_initializeService()` and `_finalizeService()` together, even when one implementation is intentionally empty. Group service lifecycle hooks in a dedicated access-specifier block, separate from ordinary interface methods.
------
5. # Source Files
    1. ## Order of Includes
        * The first `#include` must contains related header file of this source file
        * The rest is exactly the same as in [General For Source Files](#general-for-source-files-1)
    2. ## Namespaces
        * Put implementation helpers used only within a source file in `namespace Detail` near the top of the enclosing namespace. All functions in `Detail` must be `static`.
        * When a source file defines `namespace Helper`, nest `namespace Detail` inside it.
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
