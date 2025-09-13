# Logger

C++ type: Logger class

## Internal private members

* `std::mutex` m_mutex => used for thread locking when operating on internal members
* `std::atomic<gw::log::LogLevel>` m_log_level => used to determine what is the max log level which will be printed to output stream (default std::cout)
* `std::atomic<bool>` m_should_color_log_level_message => used to determine if the logger should print log level message colored or not

## Default values

* m_log_level = gw::log::LogLevel::None
* m_should_color_log_level_message = true

## Types provided

### Handle

Description: this is just an alias to Logger type

### LoggerConfig

Description: used to store values for Logger members in one place

#### Members

* `gw::log::LogLevel` log_level
* `bool` should_color_log_level_message

## Methods provided

### General methods

#### println

```
Arguments: const gw::log::Message&, std::ostream& output_stream = std::cout

Returns: void

Action: prints message to output stream if provided any, or prints to std::cout. It also adds a new line at the end
```

#### print

```
Arguments: const gw::log::Message&, std::ostream& output_stream = std::cout

Returns: void

Action: prints message to output stream if provided any, or prints to std::cout
```

#### configure

```
Arguments: const gw::log::LoggerConfig&

Returns: void

Action: configures internal members which were provided in the LoggerConfig structure

Important notice:

* If you do not set a certain member of the LoggerConfig structure and you pass it to the method,
it will be considered that you default initialized that member.
* E.g. setting m_should_color_log_level_message = false, but not log_level, when actually log_level
will be automatically set to gw::log::LogLevel::None
```

### Getters

#### getLogLevel

```
Arguments: void

Returns: value inside m_log_level
```

#### getHandle

```
Arguments: void

Returns: reference to a statically alocated (inside the method) Logger type
```

#### getShouldColorLogLevelMessageStatus

```
Arguments: void

Returns: value inside m_should_color_log_level_message
```

### Setters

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