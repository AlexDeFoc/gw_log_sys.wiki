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

## Changing log Level

```
// Setting
msg.setLogLevel(gw::log::Level::Info);

// Checking
msg.getLogLevel();
```

## Changing prefix

```
// Changing log level
msg.setLogLevel(gw::log::Level::Info); // using Info level color

// Changing prefix
msg.setPrefix("[REQUEST]");

// Checking
msg.getPrefix();
```

## Changing prefix color

```
// Changing log level
msg.setLogLevel(gw::log::Level::Info); // using Info level color

// Changing prefix color
msg.setPrefix("\x1b[31"); // ansi red color

// Checking
msg.getPrefix();
```

## Changing text
```
msg.setText("This is a text msg!");

msg.getText();
```

## Changing default prefix

```
gw::log::Defaults::Handle& defaults_handle = gw::log::Defaults::getHandle();

defaults_handle.setPrefix(gw::log::Level::Info, "[info]"); // this will change all instances of the prefix used by the info log level
```