## [Swiss Cross](http://forresto.github.com/turtle-svg/#code/jY7LDoIwEEX3/Yq7LIlIwWCMRFcuXfoDDZliEyimlLow/LsFNUaN0d2cM3ceSYKdlWdIWCp722lP6E6ypFjputamQrCe1sxLi46qhozbk6ncERukecFUb0qnW4PeaMe1IytHjHBhgFZ4KmwhbhpvYcRIo2JqWC7mWX6HrynFX175Ff9n6cAG1rSeDi1fiBkyEazrrRk5WQWY5pah+Dz+aF0B)

    // Draw a recursive space-filling curve:
    var segmentLength = 15;
    function unit(iteration) {
      if (iteration > 0) {
        unit(iteration - 1);
        r(0.25);
        unit(iteration - 1);
        f(segmentLength);
        unit(iteration - 1);
        r(0.25);
        unit(iteration - 1);
      }
    }
    moveTo(30, 20);
    turnTo(3/8);
    unit(6);
    f(segmentLength);
    unit(6);

<a href="http://www.flickr.com/photos/forresto/8447807698/" title="cross-folded by fo.ol, on Flickr"><img src="http://farm9.staticflickr.com/8373/8447807698_d61b0707ba.jpg" width="375" height="500" alt="cross-folded"></a>

***

## [golden spirograph](http://forresto.github.com/turtle-svg/#code/PY/NUsMgFIX3PMVZgjgCSbtK03VdOOPCF8BILDM0VIh1HCfvLn+6uXAv57ucIwTevXszC+LVBu3w+g0ldphsmJyBDlMkNx3wfHrECKrA8aTX80P8CCvdMwaBbiBk/lym1fqlLaNx0s6wHwJk2CZUDqkR4uJv5sXTTt6jkyzPvs7WGYpC4AiFglUwrub6xzYlaBkeKsBQxcBMFRva3VEl6r67HOZ/nknOa7eVWlVjO0WOmZ83shHSrPYyeVX7bJbMPoCWRKMcYA/dLlXOq4sWvc9SpD7Qvvy9/QI=)

    // golden spiral by 1/4 circle arcs
    var PHI = (1 + Math.sqrt(5)) / 2;
    
    function golden(scale){
      var i = 0;
      //moveTo(20, 20);
      while( scale > 1 ){
        var step = 0;
        while (step < scale) {
          f(1);
          l(1/scale * 1/4);
          step++;
        }
        scale = scale / PHI;
      }
    }
    
    moveTo(300, 150);
    
    for (var i=0; i<24; i++) {
      golden(350); 
      r(3/4);
    }

<img src="http://i.imgur.com/CTOJf52.png"> 

***

## [Swirl necklace](http://forresto.github.com/turtle-svg/#code/JY7BCoMwEETv+Yo5plUwrVQo6rWnHvsDwSYQiK5soh6K/94Y9zTMewy7akbYHHv0sMs0REeTDNHMoYTVwwU/AVhiyDWZrlctXJd5CkVxciAuPL2NjfJWZYgC7kzXY6XN0kireRFvmr/ykbtd7K0QR/8heVeqRK1UIqKqMC4+utmbALKoodlgIPIifyuf6Uo0TZPsPw==)

    var swirl = function(steps, fac) {
      for (var i=0; i<steps; i++) {
        turnLeft(1/steps + i/steps*fac);
        moveForward(5);
      }
    };
    
    moveTo(200, 300);
    
    // multiples of 3 are cool
    swirl(9999, 666);

<img src="http://i.imgur.com/Z8vr58F.png"> 

***

## [Groovy pentagon](http://forresto.github.com/turtle-svg/#code/JY07CoBADET7PcWUkRWNhdXqYcQPBERl46cQ7+4au2HeG+bsIvSSOKPFdCz9LutCuo+b5lAZRs1wO2BaI+hMrrQcII0ZKXj/82SQZMHSTFVpU3hwwcy1gcc9wdkVVTVzjq9+AQ==)

    var swirl = function(steps, sides) {
      for (var i=0; i<steps; i++) {
        f(i);
        l(1/sides + 0.0005);
      }
    };
    swirl(1500, 5);

<img src="http://i.imgur.com/mbqdAIc.png"> 

***

## [A random walk that tiles](http://forresto.github.com/turtle-svg/#code/hc2xDoIwEAbgvU/xj0WkFBMn0UHFSYwx7oYEiB1oTSkIMby7FQYT0Xi54fLnvjvfx1FnZYlNvIWL6HCOTjAKupKM5ErTOtEQS76ACANuyw6u6+BBAFNpuc9yQzkLvDgxV6YTmaqCOhPOZs7CrhSqznZK3xOd0qBPbIsc9HJTpTBCSdZghTnnw8lBrFvq2WgK3pNuZNqvxoIX+2EahPgUf56MgV1/f+gIeQI=)

```
for(var i=0; i<10000; i++) {
  turnLeft(0.1-Math.random()*0.2);
  moveForward(1);
  
  if (_position.x > 500) {
    moveBy(-500, 0);
  }
  if (_position.y > 500) {
    moveBy(0, -500);
  }
  if (_position.x < 0) {
    moveBy(500, 0);
  }
  if (_position.y < 0) {
    moveBy(0, 500);
  }
}
```

<img src="http://i.imgur.com/FF2Zy7m.png"><img src="http://i.imgur.com/FF2Zy7m.png"><img src="http://i.imgur.com/FF2Zy7m.png"><img src="http://i.imgur.com/FF2Zy7m.png"><img src="http://i.imgur.com/FF2Zy7m.png"><img src="http://i.imgur.com/FF2Zy7m.png">

***

## [Penrose triangle path](http://forresto.github.io/turtle-svg/#code/jU5LCsIwEN3nFLNLapVGC25id17BVelC26kGQ1JSraB4d/OpoEjB1cz7zHsz7C30ssEeCsgFGQK8o0ecR3w5yfrsiPWIa6OM9f6SWmzoHOhBXdHPo0XUtBKEtMYC82ZZcAFyEyrckqYJPAjEDBaTSlklwnEt882LUDfLA6XYMgunP4ZJ+VvIVqP0PnKgQ73r2D/5dlL++C82uNCtuWkf+yQv)

Path doesn't overlap

```
var sides = 3;
var size = 300;
var thick = 60;
var colors = ['red', 'blue', 'green'];

for (var i=0; i<sides; i++) {
  color(colors[i]);
  f(size-thick*3);
  l(1/sides);
  f(size-thick);
  l(1/sides);
  f(size);
  l(1/sides/2);
  f(thick);

  penUp();
  l(1/sides);
  f(size-thick);
  r(1/sides);
  f(size-thick*3);
  l(1/2);
  penDown();
}
```

![penrose path](http://i.imgur.com/VXjFHNP.png)