# Private members

```
std::mutex m_mutex : used to make methods thread safe
gw::log::Level m_log_level_limit : used to limit which message is printed based on its log level
```

# Default values

```
m_log_level_limit = gw::log::Level::None
```

# Singleton support

```
* gw::log::Logger::getHandle() : used to get a handle reference
```

# Methods

## General functions

### println
```
Arguments:
* const gw::log::Message&

Return:
* void

Action:
* prints message with a new line
```

### print
```
Arguments:
* const gw::log::Message&

Return:
* void

Action:
* prints message
```

## Setters

### setLogLevelLimit
```
Arguments:
* gw::log::Level log_level

Return:
* void

Action:
* sets this->m_log_level_limit = log_level
```

## Getters

### getLogLevelLimit
```
Arguments:
* void

Return:
* gw::log::Level

Action:
* returns this->m_log_level_limit
```

# Code examples

## Changing log level limit

```
logger.setLogLevelLimit(gw::log::Level::Info); // this will prevent any message with a log level higher then info to be printed
```

## Printing a message with a new line

```
gw::log::Message msg{};
msg.setText("This is a message!");

logger.println(msg);
```

## Printing a message without a new line

```
gw::log::Message msg{};
msg.setText("This is a message!");

logger.print(msg);
```