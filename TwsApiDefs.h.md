## Why this file in TWSApiC++
In my opinion, this [TwsApiDefs.h](https://github.com/JanBoonen/TwsApiCpp/blob/master/TwsApiC++/Api/TwsApiDefs.h?ts=4), or something alike, should be part of the basic IB TWS API files.
Why?
Just ask yourself following questions:
* what values can I fill in for the order::orderType field and what is the correct spelling. Or when you read the source code
* what does value 2 mean when used in parameter exerciseAction in the call Eclient::exerciseOptions( TickerId id, const Contract &contract, int exerciseAction, ...)
* when I make a typo, how can I discover that before even starting testing? Wouldn't that safe a lot of time?

[TwsApiDefs.h](https://github.com/JanBoonen/TwsApiCpp/blob/master/TwsApiC++/Api/TwsApiDefs.h?ts=4) gives a solution for all these questions. 

Note: maintaining this TwsApiDefs.h file should be seen as a collaborate effort because the possibilities of the IB api are extensive and growing.

## Basic use
The purpose of thsi text is how to use it, not how it was implemented. See [Enumerations.h](https://github.com/JanBoonen/TwsApiCpp/blob/master/TwsApiC++/Api/Enumerations.h?ts=4)

[TwsApiDefs.h](https://github.com/JanBoonen/TwsApiCpp/blob/master/TwsApiC++/Api/TwsApiDefs.h?ts=4) defines
* an identifier for each numeric or string parameter or field with a limited count of different values possibleyou must specify in a parameter or field of the many classes
* implements some functions that help with the correct formatting of fields like dates etc.

Using these identifiers makes reading the code easier and allows the compiler to check for the correct spelling.
I.e. writing OrderType::MRKT will raise a compilation error as the correct way is OrderType::MKT, whilst writing 'MRKT' or 'MRK' will both compile. One will work, one not.

Reading ExerciseAction::Lapse for parameter exerciseAction in the call Eclient::exerciseOptions( TickerId id, const Contract &contract, int exerciseAction, ...) will bell a ring, reading the number 2 instead is harder to understand.

Examples of functions are
* EndDateTime(2013,02,20) returns "20130220 00:00:00"
* DurationStr(1, *DurationHorizon::Months) returns "1 month"


Conversion between the identifiers and their numeric or string representation is possible:

```C++
 void orderStatus( OrderId orderId, const IBString& status, ... )
 {
 ...
	// from string to its numeric value
	switch( OrderStatus(status) )
	{
		case OrderStatus::PendingSubmit : ... break;
		case OrderStatus::PendingCancel : ... break;
		case OrderStatus::PreSubmitted  : ... break;
		case OrderStatus::Submitted     : ... break;
		case OrderStatus::Cancelled     : ... break;
		case OrderStatus::Filled        : ... break;
		case OrderStatus::_INVALID_     : printf("New unknown status value: %s", (const char*)status); break;
		default:
	}

	// or
	OrderStatus O1(status); // can be OrderStatus::_INVALID_

	// or test immediately whether the spelling is correct/known in the assignment
	OrderStatus O2;
	if( !O2 *= status ) {
		// unknown, O2 == OrderStatus::_INVALID_
	}


	// from the identifiers to string
	IBString S1 = *OS; // *OS is of type (const char *), can be "_INVALID_"
	IBString S2 *= OS; // *OS is of type (const char *), can be "_INVALID_"
 ...
 }
```
The case OrderStatus::\_INVALID\_ catches any (new) value added by IB but not yet defined in TwsApiC++. At least, you get a message instead of letting it pass unnoticed!

## More advanced
It is possible to iterate through the different possible values defined for a field or parameter. The file [history.cpp](https://github.com/JanBoonen/TwsApiCpp/blob/master/TwsApiC++/Test/Src/History.cpp?ts=4) shows an possible use. It checks command line parameter value and in case of an error, it dumps the list of known values to the screen.

Just an example with the order::orderType 
```C++
	for( OrderType ::iterator i = OrderType ::begin(); i != OrderType ::end(); ++i ) {
		printf( "\'%s\', ", i->second );
	}
	printf("\n");
```
It will print at this moment (version v9.71-01)
'MKT', 'MKTCLS', 'LMT', 'LMTCLS', 'PEGMKT', 'STP', 'STPLMT', 'TRAIL', 'TRAILLIMIT', 'REL', 'VWAP', 'NONE',

According to [Basic Orders v9.72 documentation](http://interactivebrokers.github.io/tws-api/basic_orders.html#gsc.tab=0), the list should look like "BOX TOP", "LIT", "LMT", "LOC", "MIT", "MKT PRT", "MKT", "MOC", "MTL", "PASSV REL", "PEG BENCH", "PEG MID", "PEG MKT", "PEG STK", "REL", "Rel + LMT", "Rel + MKT", "STP LMT", "STP PRT", "STP", "TRAIL LIMIT", "TRAIL", "VOL",
But then again according to the [9.71 documentation](https://www.interactivebrokers.com/en/software/api/api.htm) ...

May I repeat former notice: maintaining this TwsApiDefs.h file should be seen as a collaborate effort.


