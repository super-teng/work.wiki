package com.baidu.waimai.rest;


import java.lang.reflect.Field;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

/**
 * 对反射中的所有例子进行深度剖析
 * Created by superTeng_iwm on 2017/7/11.
 */
public class Reflect {
    /**
     * 我们传统创建对象的方式通常是使用new关键字的方式进行创建，我们java是先生成字节码文件
     * 在生成二进制可执行文件，在编译生成字节码文件的时候就已经知道了当前所要创建对象的具体
     * 类型，反射的思想是在编译生成字节码文件的时候并不知道当前所要创建的对象类型，而是在具体
     * 执行的时候才进行真正的解释创建对象，创建方式更为灵活，与程序高度解耦，因为可以通过读
     * 配置文件字符串的方式反射创建对象，但同样由于运行时现解释执行找到类去操作浪费了大量的
     * 效率，所以在小程序的使用上不是十分的推荐，但在框架的使用上反射就使用的非常频繁了。
     */

    public void getPerson() throws ClassNotFoundException, NoSuchMethodException, NoSuchFieldException, InvocationTargetException, IllegalAccessException, InstantiationException {
        //第一种方式
//        Class<?> personClass = Class.forName("com.baidu.waimai.rest.Person");
        //第二种方式
        Class<?> personClass2 = Person.class;
        Object obj =  personClass2.newInstance();
        System.out.println(personClass2.getPackage());
        //第三种方式
        Reflect.Person preson = new Reflect().new Person();
        //通过反射获取其下的方法
        Method method = personClass2.getMethod("getAge");
        //获取具体属性
        Field field = personClass2.getField("name");
        //执行
        System.out.println(method.invoke(obj));
        System.out.println(field.getType());
    }

    public static void main(String[] args) throws ClassNotFoundException, NoSuchMethodException, InvocationTargetException, IllegalAccessException, NoSuchFieldException, InstantiationException {
        Reflect reflect = new Reflect();
        reflect.getPerson();
    }


    public class Person{
        public String name;
        public int age;

        public Person(){

        }
        public Person(String name,int age){
            this.name = name;
            this.age = age;
        }

        public String getName() {
            return name;
        }

        public void setName(String name) {
            this.name = name;
        }

        public int getAge() {
            return age;
        }

        public void setAge(int age) {
            this.age = age;
        }
    }

}

