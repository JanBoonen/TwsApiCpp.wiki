# History

## How it started

TwsApiC++ is around since 2007 and its first implementation was for the api version 9.1 and by then, its main purpose was to have an implementation that was **portable** and a more pure **library**: a library that did not depend on a gui (windows) to get the eWrapper methods called, and that could be used in a **console** program.

Other solutions did exist at that time, but most were and/or C oriented, and/or totally new implementations to parse the incoming datastream on the socket. Seeing though the many efforts the IB programmers put in the source code to be **backwards compatible with the different TWS versions** the API had to talk to,  I wasn't comfortable with these new implementation. Therefore, I chose to use the original sources as a basis and include them in the project without changing a single character: safety and future oriented! To adhere as close as possible to the behaviour of the API wrapped in the Windows gui, an automatic reading of the socket was implemented. The current version gives you the choice.


## Motivation for current version

In version 9.61 in 2009, the posix socket implementation was offered by IB.

Normally, the need for a library such as TwsApiC++ would end. But in fact and sadly enough, and I think on request of some C++ client programmers, **IB exposed the posix socket api in their new IB TWS api**. The result was a more complex api and one that was not backward compatible with the non posix api!

I was astonished. As an application programmer, I couldn't care less how the IB C++ api implementation would communicate with the TWS! Using sockets is an implementation choice of IB, not part of the interface. I also would expect the api promises the programmer a robust connection with TWS, one the programmer could rely on that everything was send and received. But no, **the programmers using the IB posix api must
* **use **low level macro's** such as FD_ZERO and FD_SET
* use the **socket select() operating system call** most C++ programmers,  even seasoned ones, will never ever use
* became **responsable to handle the situation when not every data was send** immediately to the TWS after an eClient method call! Yes really, the programmer must check for it when using the posix api, otherwise the request will not be send until the next call to eClient!
Not very reliable.

I couldn't believe what I saw in the example posix C++ program in the TestPosixSocketClient directory. **Conclusion: with the posix implementation, using the IB TWS C++ api became even harder!**

The goal of the TwsApiC++ library now is: back to basics and offering a robust and solid library for the TWS C++ API programmers:

**Robust**:
* implementation is hidden from the user, but the user has everything to make full use of the IB api
* un trapped exceptions thrown from the users code during the eWrapper method executions are trapped and reported to the user. This protects the internal IB code from becoming unstable or getting the code into an endless loop because the data would be offered again.
* simultaneous calls to eClient is save due to the wrapping of each eClient method in a critical section. This protects internal EClientSocketBase::m_outBuffer from corruption. This is especially worthy in the case when a trading system makes calls to eClient form within the eWrapper running in a seperate thread.



**Easy to use**:
* only knowledge of the basic classes is needed, not more: learning TwsApiC++ equals learning the non posix IB C++ api, and it is easier and less complex then the EPosixClientSocket api which is an extension of the normal functional IB api, forcing the programmer to know how to program sockets.
* including file TwsApiL0.h is sufficient to have access to all classes needed, everything is available
* possibility for a separate thread handling the incoming data and calling the eWrapper methods automatically
* possibility to use the file TwsApiDefs.h where all values are defined the programmer should know about to fill in the parameters and fields to make the correct request in the eClient. The values are then checked against typos at compile time, not runtime.



**Solid**:
* extra code to ensure all data is send to the TWS 
* when connecting or disconnecting, EWrapperL0::connectionOpened() (an extra method) and EWrapperL0::connectionClosed() are guaranteed to be called, even if the connection is closed by the TWS instead of eClient::close()