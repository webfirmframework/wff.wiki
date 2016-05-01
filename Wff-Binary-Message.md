### Wff Binary Message

Wff binary message is a message format which can hold binary data. Unlike in bson/json, wff binary message is a collection of name-values pairs where both name and values can be binary data and it can also have duplicate names. It's implemented in `com.webfirmframework.wffweb.util.WffBinaryMessageUtil`. The length of wff binary message is less than that of a bson bytes. And encoding and decoding of wff binary message is many times faster than bson format. It is proved in `com.webfirmframework.wffweb.util.WffBinaryMessageUtilTest` test case.

We will be using wff binary message wherever possible in wffweb framework, eg a chat feature may need to transfer data across networks and clients.

The wff binary message is composed as follows :- 

The first byte represents the maximum number of bytes for name length bytes. The second byte represents the maximum number of bytes for the value length bytes. The remaining bytes represent the name-value pairs.

#### Name value pair :-

| name length bytes | name bytes | value length bytes | value bytes |
|-------------------|:----------:|-------------------:|------------:|

Here, the name length bytes is the length of name bytes and value length bytes is the length of value bytes.

If the value bytes is an array of values then each value is prepended with length of value and will be appended with char _A_.

#### Value as an array :-

| total value length bytes | value length bytes | value bytes | value length bytes | value bytes | _A_ |
|--------------------------|:------------------:|------------:|-------------------:|------------:|----:|

Here, _total value length bytes_ = sum of (_value length bytes_ + _value bytes_ + _value length bytes_ + _value bytes_) no. of bytes.And, _A_ is represented as the extra identifier byte which represents the value as an array. The _total value length bytes_ doesn't include the length of _A_ (i.e. 1).

###### WffBinaryMessageUtil sample usage :-
Code samples of `com.webfirmframework.wffweb.util.WffBinaryMessageUtil` is given in [this link](https://gist.github.com/webfirmframework/57c971cfdc211c50296e454f8317e387#file-wffbinarymessageusage-java).


We will soon implement wff binary message algorithm in other languages like javascript, objective-c etc... Or, if you want us to immediately implement this algorithm in any other languages, [please create a ticket for it](https://github.com/webfirmframework/wff/issues/new).