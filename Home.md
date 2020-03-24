1) # Find all sub string if a given string/ array
function getAllSubstrings(str) {
  var i, j, result = [];

  for (i = 0; i < str.length; i++) {
      for (j = i + 1; j < str.length + 1; j++) {
          result.push(str.slice(i, j));
      }
  }
  return result;
}

2) # if a string is palindrome
ans 1. function palindrome(str){
	let revStr = str.split('').reverse().join('');
	return (revStr == str)
}
ans 2. function palindrome(str){
	let mid = Math.floor(str.length/2);
	let isPalind = true;
	for(let i=0;i<mid;i++) {
		if(str[i] != str[str.length-i-1]) return false
	}
	return true
}
3) Given a string, reverse each word in the sentence

