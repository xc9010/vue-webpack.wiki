var a=[];
var b={};

1,低版本会有兼容性问题
* Array.isArray(a);//true
* Array.isArray(b);//false

2,
* Object.prototype.toString.call(a)  === '[object Array]'//true
* Object.prototype.toString.call(b)  === '[object Array]'//false

3,
* typeof a === 'object' && !isNaN(a.length)//true
* typeof b === 'object' && !isNaN(b.length)//false