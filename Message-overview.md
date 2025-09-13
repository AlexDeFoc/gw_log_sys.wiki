# Message

C++ type: Message class

## Internal private members

* `std::mutex` m_mutex => used for thread locking when operating on internal members
* `std::string` m_text => stores the text part of a message, the part which will be printed to the screen
* `std::atomic<gw::log::LogLevel>` m_log_level => used to tell the logger which log level message to prefix the message text
* `std::atomic<bool>` m_should_color_log_level_message => used to tell the logger if the message should be printed in color or not

## Default values

* m_text = "Invalid text"
* m_log_level = gw::log::LogLevel::None
* m_should_color_log_level_message = true

## Types provided

### MessageConfig

Description: used to store values for Logger members in one place

#### Members

* `std::string` text
* `gw::log::LogLevel` log_level
* `bool` should_color_log_level_message

## Methods provided

### General methods

#### configure

```
Arguments: const gw::log::MessageConfig&

Returns: void

Action: configures internal members which were provided in the MessageConfig structure

Important notice:

* If you do not set a certain member of the MessageConfig structure and you pass it to the method,
it will be considered that you default initialized that member.
* E.g. setting m_should_color_log_level_message = false, but not log_level, when actually log_level
will be automatically set to gw::log::LogLevel::None
```

### Getters

#### getText

```
Arguments: void

Returns: value inside m_text
```

#### getLogLevel

```
Arguments: void

Returns: value inside m_log_level
```

#### getLogLevelMessage

```
Arguments: void

Returns: std::string_view

Action: based on the store value inside m_log_level it will return a log level message.
        E.g. [INFO] for m_log_level = gw::log::LogLevel::Info
```

#### getShouldColorLogLevelMessageStatus

```
Arguments: void

Returns: value inside m_should_color_log_level_message
```

### Setters

#### setText

```
Arguments: std::string_view

Returns: void

Action: sets m_text
```

#### setLogLevel

```
Arguments: gw::log::LogLevel

Returns: void

Action: sets m_log_level
```

#### setShouldColorLogLevelMessageStatus

```
Arguments: bool

Returns: void

Action: sets m_should_color_log_level_message
```