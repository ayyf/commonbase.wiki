1.web前端身份证号码校验
var reg=/(^\d{15}$)|(^\d{18}$)|(^\d{17}(\d|X|x)$)/;
if(!reg.test(identityCard)){
   alert("身份证号码不正确");
}
