using System;
using System.Threading;
public class Debounce
{
private Timer _timer;
private readonly object _lock = new(); private bool _immediateInvoked = false;
public Action DebounceAction(Action action, int milliseconds, bool immediate = false)
{
return () =>
{
lock (_lock)
{
 
if (immediate && !_immediateInvoked)
{
action();
_immediateInvoked = true;
}
_timer?.Dispose();
_timer = new Timer(_ =>
{
lock (_lock)
{
_timer?.Dispose();
_timer = null; if (!immediate)
{
action();
}
_immediateInvoked = false;
}
}, null, milliseconds, Timeout.Infinite);
}
};
}
}
public class Program
{
public static void Main()
{
var debounceHelper = new Debounce();
Action log = () => Console.WriteLine("Executed (Trailing Debounce)"); var debouncedLog = debounceHelper.DebounceAction(log, 1000); debouncedLog();
debouncedLog(); debouncedLog(); Thread.Sleep(1500);
Action immediateLog = () => Console.WriteLine("Executed (Leading Debounce)");
var debouncedImmediate = debounceHelper.DebounceAction(immediateLog, 1000, true); debouncedImmediate();
debouncedImmediate(); Thread.Sleep(1500); debouncedImmediate();
}
}
