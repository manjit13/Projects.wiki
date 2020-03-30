Debouncing is javascript practice, to optimize broswer performence, by reducing rate at which time consuming functionality /code is called.

_- is javascript practice_

_- reduces rate at which time consuming functions are being called_

_- hence optimize browser performance_

code:
`

// code
function debounce( func, delay) {
   var timer;
   return function() {
     clearTimeout(timer)
     var that = this;
     var arg = arguments;
     timer= setTimeout(function(){func.apply(that, arg)}, delay)
   }

}
`

**usage:** 
1) suggestion text on change of input, wait for user to stop typing and then call the api
2) load content on scroll, if scroll event is fired too frequently, there might be performance impact, thus scroll event must make use of debouncing