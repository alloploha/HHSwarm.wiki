Полный текст ошибки:
> Message: Test method HHSwarm.Native.Protocols.Tests.TcpClientTests.SendAsyncTest threw exception: 
> System.Net.Sockets.SocketException: An attempt was made to access a socket in a way forbidden by its access permissions

Это происходит в момент открытия порта серверной части, например через [TcpListener](https://docs.microsoft.com/ru-ru/dotnet/api/system.net.sockets.tcplistener?view=netframework-4.6).
Тесты используют те же TCP/UDP порты, что и игра: 1870, 1871.

Как описано в статье https://ardalis.com/attempt-made-to-access-socket/ , система обновлений Windows иногда может резервировать целые диапазоны для себя, и поэтому они становятся недоступными для других программ.

Единственный вариант как это обойти - это удостовериться, что интересуемый порт действительно попадает в зарезервированный диапазон `netsh interface ipv4 show excludedportrange protocol=tcp`, и затем поменять настройки тестов в [LiveAccountAndServer.runsettings](../tree/main/LiveAccountAndServer.runsettings)