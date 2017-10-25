* #ReflectionFunction($funcname)
* 类似的使用还有 ReflectionClass($classname)  通过一个类名的反射 从而实例化得到这个类的实例 用于操作
* $f = new \ReflectionFunction($func);
* $start = $f->getSatrtLine();
* $end   = $f->getEndLine();
* $fileList = file($f->getFileName());
* //这样的话我们就能够通过一个函数名称从而能能够获取到该函数具体的代码详情是什么样的了