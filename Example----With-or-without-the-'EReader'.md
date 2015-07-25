The following is a basic framework when using the EReader

```C++
#include "TwsApiL0.h"

class YourEWrapper: public EWrapperL0 {
  public:

  ...
}

int main {
    YourEWrapper  YW();
    EClientL0*    EC = EClientL0::New( &YW );

    if( EC->eConnect( "", 7496, 100 ) ) {
      
      while( NOT DONE ) {
        ...
      }      

    }

    EC->eDisconnect();
    delete EC;
}
```

The following is a basic framework when not using the EReader

```C++
#include "TwsApiL0.h"

class YourEWrapper: public EWrapperL0 {
  public:
  YourEWrapper( void ): EWrapperL0( false ) {}

  ...
}

int main {
    YourEWrapper  YW();
    EClientL0*    EC = EClientL0::New( &YW );

    if( EC->eConnect( "", 7496, 100 ) ) {

      while( NOT DONE ) {
        EC->checkMessages();
        ...
      }      

    }

    EC->eDisconnect();
    delete EC;
}
```