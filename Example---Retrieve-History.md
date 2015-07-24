```C++
/*========================================================================
 * TwsApiC++ - Demonstration program
 * Retrieving historical data from Interactive Brokers
 * See the ///blocks for some explanation
 *========================================================================
 */

///Easier: Just one include statement for all functionality
#include "TwsApiL0.h"

///Faster: Check spelling of parameter at compile time instead of runtime.
#include "TwsApiDefs.h"
using namespace TwsApi; // for TwsApiDefs.h

///Faster: Derive from EWrapperl0 and implement only the methods you need.
class YourEWrapper: public EWrapperL0 {

  public:
  bool m_Done, m_ErrorForRequest;
  bool notDone( void ) { return !(m_Done || m_ErrorForRequest); }
 
  ///Easier: The EReader calls all methods automatically(optional)
  YourEWrapper( bool runEReader = true ): EWrapperL0( runEReader ) {
    m_Done            = false;
    m_ErrorForRequest = false;
  }

  ///Methods winError & error print the errors reported by IB TWS
  virtual void winError( const IBString& str, int lastError ) {
    fprintf( stderr, "WinError: %d = %s\n", lastError, (const char*)str );
    m_ErrorForRequest = true;
  }

  virtual void error( const int id, const int errorCode, const IBString errorString ) {
    fprintf( stderr, "Error for id=%d: %d = %s\n"
	       , id, errorCode, (const char*)errorString );
    m_ErrorForRequest = (id > 0);
    // id == -1 are 'system' messages, not for user requests
  }


  ///Safer: uncatched exceptions are catched before they reach the IB library code.
  ///       The Id is the tickerId, the orderId, or the reqId, or -1 when no id known
  virtual void OnCatch( const char* MethodName, const long Id ) {
    fprintf( stderr, "*** Catch in EWrapper::%s( Id=%ld, ...) \n", MethodName, Id );
  }
  
  ///Faster: Implement only the method for the task.
  /// => TwsApiC++  provides an empty implementation for each EWrapper method.
  virtual void historicalData( TickerId reqId, const IBString& date
                             , double open, double high, double low, double close,int volume
                             , int barCount, double WAP, int hasGaps ) {

    ///Easier: EWrapperL0 provides an extra method for checking the end of the data is reached for the request.
    if( IsEndOfHistoricalData(date) ) {
      m_Done = true;
      return;
    }

    fprintf( stdout, "%10s, %5.3f, %5.3f, %5.3f, %5.3f, %7d\n"
      , (const  char*)date,  open,  high,   low, close, volume );
  }
}

//========================================================================
// main entry
//========================================================================
int main {
    ///Easier: just allocate your wrapper and instantiate the EClientL0 with your wrapper.
    YourEWrapper  YW( false );                      // false to not use the EReader
    EClientL0*    EC = EClientL0::New( &YW );

    ///Easier: All structures defined by IB are immediately available. Here the Contract.
    Contract          C;
    C.symbol          = "MSFT";
    C.secType         = *SecType::STK;              // "STK"
    C.currency        = "USD";
    C.exchange        = *Exchange::IB_SMART;        // "SMART"
    C.primaryExchange = *Exchange::AMEX;            // "AMEX"

    ///Use of TwsApiDefs.h makes code self explanatory, i.e. UseRTH::OnlyRegularTradingData instead of true or 1.
    if( EC->eConnect( "", 7496, 100 ) ) {
      EC->reqHistoricalData
        ( 20
        , C
        , EndDateTime(2013,02,20)                   // 20130220 00:00:00
        , DurationStr(1, *DurationHorizon::Months)  // "1 M"
        , *BarSizeSetting::_1_day                   // "1 day"
        , *WhatToShow::TRADES                       // "TRADES"
        , UseRTH::OnlyRegularTradingData            // 1
        , FormatDate::AsDate                        // 1
        ); 

      ///Easier: Call checkMessages() in a loop. No need to wait between two calls, gives optimal response for less then 1% cpu consumption when idle (no incomming messages)
      while( YW.notDone() ) {
        EC->checkMessages();
      }
      
    }

    EC->eDisconnect();
    delete EC;
}
```