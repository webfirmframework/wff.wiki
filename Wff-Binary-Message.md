Wff binary message is a message format which can hold binary data. Unlike in bson/json, wff binary message is a collection of name-values pairs where both name and values can be binary data and it can also have duplicate names. It's implemented in `com.webfirmframework.wffweb.util.WffBinaryMessageUtil`. The length of wff binary message is less than that of a bson bytes. And encoding and decoding of wff binary message is many times faster than bson format. It is proved in `com.webfirmframework.wffweb.util.WffBinaryMessageUtilTest` test case. We have a made a major improvement in the algorithm and its implementation, it will be available since wffweb-1.1.5.

We will be using wff binary message wherever possible in wffweb framework, eg a chat feature may need to transfer data across networks and clients.

The wff binary message is composed as follows :- 

The first byte represents the maximum number of bytes for name length bytes. The second byte represents the maximum number of bytes for the value length bytes. The remaining bytes represent the name-values pairs.

#### Name value pair :-

| name length bytes | name bytes | values length bytes | values bytes |
|-------------------|:----------:|-------------------:|------------:|

Here, the name length bytes is the length of name bytes and values length bytes is the length of values bytes.

The values bytes is an array of value bytes.

#### Values composition :-

| total values length bytes | value length bytes | value bytes | value length bytes | value bytes |
|---------------------------|:------------------:|------------:|-------------------:|------------:|

Here, _total values length bytes_ = sum of (_value length bytes_ + _value bytes_ + _value length bytes_ + _value bytes_) no. of bytes. (we have removed extra identifier byte A from wff binary message version 1. Its implementation will be available since wffweb-1.1.5)

###### WffBinaryMessageUtil sample usage :-
Code samples of `com.webfirmframework.wffweb.util.WffBinaryMessageUtil` is given in [this link](https://gist.github.com/webfirmframework/57c971cfdc211c50296e454f8317e387#file-wffbinarymessageusage-java).


We will soon implement wff binary message algorithm in other languages like javascript, objective-c etc... Or, if you want us to immediately implement this algorithm in any other languages, [please create a ticket for it](https://github.com/webfirmframework/wff/issues/new).