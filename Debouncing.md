Debouncing is javascript practice, to optimize broswer performence, by reducing rate at which time consuming functionality /code is called.
- is javascript practice
- reduces rate at which time consuming functions are being called
- hence optimize browser performance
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