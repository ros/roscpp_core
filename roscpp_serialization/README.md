Serializing to Memory
---------------------

roscpp messages can be serialized to memory easily using the
`ros::serialization::serialize()` function.

For example:

```c++
namespace ser = ros::serialization;

std_msgs::UInt32 my_value;
my_value.data = 5;

uint32_t serial_size = ros::serialization::serializationLength(my_value);
boost::shared_array<uint8_t> buffer(new uint8_t[serial_size]);

ser::OStream stream(buffer.get(), serial_size);
ser::serialize(stream, my_value);
```

Deserializing from Memory
-------------------------

roscpp messages can also be deserialized from memory quite easily.

For example:

```c++
namespace ser = ros::serialization;

std_msgs::UInt32 my_value;

uint32_t serial_size = ros::serialization::serializationLength(my_value);
boost::shared_array<uint8_t> buffer(new uint8_t[serial_size]);

// Fill buffer with a serialized UInt32
ser::IStream stream(buffer.get(), serial_size);
ser::deserialize(stream, my_value);
```

**Note**: the above leads to a deprecation warning in recent
versions of ROS (Diamondback and beyond). The solution seems to be to
replace the last line with:

```c++
ros::serialization::Serializer<std_msgs::UInt32>::read(stream, my_value);
```

Adapting C++ Types
------------------

Due to the template-based serialization system used by roscpp since ROS
1.1, it is possible to adapt an external type for use with ROS
publish/subscribe without modifying that type at all. This is done
through a set of specialized traits classes, as well as a specialized
`Serializer` class.

### Trait Specialization

The traits required for publish/subscribe are detailed at the
[message traits](../roscpp_traits/README.md) page.

### Serializer Specialization

To define serialization for a type you must define a specialization of
the `ros::serialization::Serializer` class:

```c++
template<typename T>
struct Serializer
{
  template<typename Stream>
  inline static void write(Stream& stream, typename boost::call_traits<T>::param_type t);
  template<typename Stream>
  inline static void read(Stream& stream, typename boost::call_traits<T>::reference t);
  inline static uint32_t serializedLength(typename boost::call_traits<T>::param_type t);
};
```

Alternatively, you can define an "all-in-one" serializer:

```c++
template<typename T>
struct Serializer
{
  template<typename Stream, typename M>
  inline static void allInOne(Stream& stream, M t);
  ROS_DECLARE_ALLINONE_SERIALIZER;
};
```

Note that if you're using an all-in-one serializer, you are not allowed
to use anything but `stream.next()`. Anything requiring more
complicated behavior should use the 3-function split version.

### Example: Adapting a custom Vector3

Say you want to adapt your own vector struct for use with roscpp that is
compatible with [`geometry_msgs/Vector3`](https://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Vector3.html).

```c++
#include <ros/message_traits.h>
#include <ros/serialization.h>

struct MyVector3
{
  double x;
  double y;
  double z;
};
// compile-time assert that sizeof(MyVector3) == serializationLength(x) + serializationLength(y) + serializationLength(z)
ROS_STATIC_ASSERT(sizeof(MyVector3) == 24);

namespace ros
{
namespace message_traits
{
// This type is fixed-size (24-bytes)
template<> struct IsFixedSize<MyVector3> : public TrueType {};
// This type is memcpyable
template<> struct IsSimple<MyVector3> : public TrueType {};

template<>
struct MD5Sum<MyVector3>
{
  static const char* value()
  {
    // Ensure that if the definition of geometry_msgs/Vector3 changes we have a compile error here.
    ROS_STATIC_ASSERT(MD5Sum<geometry_msgs::Vector3>::static_value1 == 0x4a842b65f413084dULL);
    ROS_STATIC_ASSERT(MD5Sum<geometry_msgs::Vector3>::static_value2 == 0xc2b10fb484ea7f17ULL);
    return MD5Sum<geometry_msgs::Vector3>::value();
  }

  static const char* value(const MyVector3& m)
  {
    return MD5Sum<geometry_msgs::Vector3>::value(m);
  }
};

template<>
struct DataType<MyVector3>
{
  static const char* value()
  {
    return DataType<geometry_msgs::Vector3>::value();
  }

  static const char* value(const MyVector3& m)
  {
    return DataType<geometry_msgs::Vector3>::value(m);
  }
};

template<>
struct Definition<MyVector3>
{
  static const char* value()
  {
    return Definition<geometry_msgs::Vector3>::value();
  }

  static const char* value(const MyVector3& m)
  {
    return Definition<geometry_msgs::Vector3>::value(m);
  }
};
} // namespace message_traits

namespace serialization
{
template<>
struct Serializer<MyVector3>
{
  template<typename Stream, typename T>
  inline static void allInOne(Stream& stream, T t)
  {
    stream.next(t.x);
    stream.next(t.y);
    stream.next(t.z);
  }

  ROS_DECLARE_ALLINONE_SERIALIZER;
};
} // namespace serialization
} // namespace ros
```

To instead use the 3-function serializer:

```c++
namespace ros
{
namespace serialization
{

template<>
struct Serializer<MyVector3>
{
  template<typename Stream>
  inline static void write(Stream& stream, const MyVector3& t)
  {
    stream.next(t.x);
    stream.next(t.y);
    stream.next(t.z);
  }

  template<typename Stream>
  inline static void read(Stream& stream, MyVector3& t)
  {
    stream.next(t.x);
    stream.next(t.y);
    stream.next(t.z);
  }

  inline static uint32_t serializedLength(const MyVector3& t)
  {
    uint32_t size = 0;
    size += serializationLength(t.x);
    size += serializationLength(t.y);
    size += serializationLength(t.z);
    return size;
  }
};

} // namespace serialization
} // namespace ros
```

Customizing generated message headers for C++
---------------------------------------------

In case you need further control on the generated message headers, or
want to provide additional custom methods which can be used with your
messages, it is possible to do so via adding specific macros, or
providing a full header for your message type. This is complementary to
[Adapting C++ types](#adapting-c-types)
outlined above, in the sense that you start from a message definition
and allow for additional / more fine-grained control of the generated
object type, instead of the other way around. A convenient effect of
this approach is that extensions applied to a message type will
immediately apply to that message nested instances as well.

**IMPORTANT**: be careful, as doing so might break the expected
message API and/or compatibility with other languages. Custom-defined
components will **replace** the auto-generated ones.

Consider you have a simple message definition

```rosmsg
# my_pkg/msg/MyVector3.msg
float64 x
float64 y
float64 z
```

it is possible to customize the generated header by defining the
appropriate macros in the file
`my_pkg/include/my_pkg/plugin/MyVector3.h`. The name of these macros
follow the structure
`<PKG_NAME>_MESSAGE_<MSG_NAME>_PLUGIN_<MACRO_TYPE>`,
where `<MACRO_TYPE>` is one of `CONSTRUCTOR`, `CLASS_BODY`,
`SERIALIZER`, `PRINTER`.

If you create file
`my_pkg/include/my_pkg/plugin/MyVector3.after.h`, it will be
included at the end of the generated message header. This can be used to
define free functions (functions in the global namespace), e.g.
operators on the message types.

You will also need to add an install target for these headers in your
package `CMakeLists.txt`, e.g. (mind the trailing `/` in the
directory name)

```cmake
install(DIRECTORY include/${PROJECT_NAME}/
  DESTINATION ${CATKIN_PACKAGE_INCLUDE_DESTINATION}
  FILES_MATCHING PATTERN "*.h"
)
```

### Example: defining a custom constructor

If you want `MyVector3` instances to have a custom initial value, you
could customize your constructor by defining the macro

```c++
#define `MY_PKG_MESSAGE_MYVECTOR3_PLUGIN_CONSTRUCTOR` 
  MyVector3_(double x = 0, double y = 0, double z = 0) 
    : x(x), 
      y(y), 
      z(z) { }
```

Notice that you have to provide a default value (or an additional
default constructor), as ROS messages are required to be default
constructible because in the subscription pipeline a new instance is
constructed and then passed to the deserializer (customization would be
possible via traits). Alternatively, additional custom constructors can
also be added without replacing the default one by defining them as
custom methods.

### Example: defining custom methods

Let's see how to define custom methods for `MyVector3`. If you want
to add multiple methods, they all need to be defined in the same macro
instance.

```c++
#include <cmath>  // for std::sqrt()
...
#define `MY_PKG_MESSAGE_MYVECTOR3_PLUGIN_CLASS_BODY` 
  double norm() const { 
    return std::sqrt(x * x + y * y + z * z); 
  } 
  
  void reset() { 
    x = 0; 
    y = 0; 
    z = 0; 
  }
```

### Example: define global namespace operators

To add functions using the generated class
to the global namespace, create file
`my_pkg/include/my_pkg/plugin/MyVector3.after.h`. These are example
contents of the file that add a comparison operator based on the
ordering of x coordinates of the vector:

```c++
bool operator<(const MyVector3& vec1, const MyVector3& vec2)
{
   return vec1.x < vec2.x;
}
```

Note that you don't have to include the generated message header in
this file (but you can if e.g. your IDE behaves better with it).

### Full control on the message

If you need even more control, e.g. to include custom field or use
custom data types, you can as well provide the full header of your
message: instead of placing it in
`my_pkg/include/my_pkg/plugin/MyVector3.h`, place it in
`my_pkg/include/my_pkg/MyVector3.h`. Remember that it is then up to
you to specify the full expected API compatible to the provided message
definition, including [message_traits](../roscpp_traits/README.md),
`serialization`, and `message_operations`. See
[Adapting a custom Vector3](#example-adapting-a-custom-vector3)
for an example redefinition of the other necessary message headers
components.
