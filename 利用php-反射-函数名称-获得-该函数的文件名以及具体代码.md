* #ReflectionFunction($funcname)

* $f = new \ReflectionFunction($func);
* $start = $f->getSatrtLine();
* $end   = $f->getEndLine();
* $fileList = file($f->getFileName());
* //这样的话我们就能够通过一个函数名称从而能能够获取到该函数具体的代码详情是什么样的了