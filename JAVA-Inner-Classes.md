# JAVA 内部类
图片
## Static Nested Classes（静态嵌套类，静态内部类）
使用static修饰的内部类我们称之为静态内部类，不过我们更喜欢称之为嵌套内部类。静态内部类与非静态内部类之间存在一个最大的区别，我们知道非静态内部类在编译完成之后会隐含地保存着一个引用，该引用是指向创建它的外围内，但是静态内部类却没有。没有这个引用就意味着：

1. 它的创建是不需要依赖于外围类的。
2. 它不能使用任何外围类的非static成员变量和方法。


## Inner Classes（成员内部类）
成员内部类也是最普通的内部类，它是外围类的一个成员，所以他是可以无限制的访问外围类的所有 成员属性和方法，尽管是private的，但是外围类要访问内部类的成员属性和方法则需要通过内部类实例来访问。

在成员内部类中要注意两点:

1. 成员内部类中不能存在任何static的变量和方法；
2. 成员内部类是依附于外围类的，所以只有先创建了外围类才能够创建内部类。



        public class OuterClass {
            private String str;
            
            public void outerDisplay(){
                System.out.println("outerClass...");
            }
        
            public class InnerClass{
                public void innerDisplay(){
                    str = "str";
                    System.out.println(str);
                    outerDisplay();
                }
            }
    
            public InnerClass getInnerClass(){
                return new InnerClass();
            }
            
            public static void main(String[] args) {
                OuterClass outer = new OuterClass();
                OuterClass.InnerClass inner = outer.getInnerClass();
                inner.innerDisplay();
            }
        }

## Local Inner Classes（局部内部类）
有这样一种内部类，它是嵌套在方法和作用于内的，对于这个类的使用主要是应用与解决比较复杂的问题，想创建一个类来辅助我们的解决方案，到那时又不希望这个类是公共可用的，所以就产生了局部内部类，局部内部类和成员内部类一样被编译，只是它的作用域发生了改变，它只能在该方法和属性中被使用，出了该方法和属性就会失效。

定义在方法里：

    public class Parcel5 {
        public Destionation destionation(String str){
            class PDestionation implements Destionation{
                private String label;
                private PDestionation(String whereTo){
                    label = whereTo;
                }
                public String readLabel(){
                    return label;
                }
            }
            return new PDestionation(str);
        }
        
        public static void main(String[] args) {
            Parcel5 parcel5 = new Parcel5();
            Destionation d = parcel5.destionation("chenssy");
        }
    }

定义在作用域内：

    public class Parcel6 {
        private void internalTracking(boolean b){
            if(b) {
                class TrackingSlip{
                    private String id;
                    TrackingSlip(String s) {
                        id = s;
                    }
                    String getSlip(){
                        return id;
                    }
                }
                TrackingSlip ts = new TrackingSlip("chenssy");
                String string = ts.getSlip();
            }
        }
        
        public void track(){
            internalTracking(true);
        }
    
        public static void main(String[] args) {
            Parcel6 parcel6 = new Parcel6();
            parcel6.track();
        }
    }


## Anonymous Inner Classes（匿名内部类）
## 内部类的意义
- 完善多重继承
- 实现事件驱动系统
- 闭包
## 参考链接
- [Java Inner Class](https://www.journaldev.com/996/java-inner-class)
- [java提高篇(八)----详解内部类](http://www.cnblogs.com/chenssy/p/3388487.html)
- [Java 中引入内部类的意义？](https://www.zhihu.com/question/21373020)