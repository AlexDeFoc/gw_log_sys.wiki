# Private members

```
std::mutex m_mutex : used to make methods thread safe
gw::log::Level m_log_level : used to set its prefix, prefix color and used by the gw::log::Logger
std::string m_text : contains the actual text in the message
std::string m_prefix : contains the prefix attributed by the log level, this will be printed in front of the message text
std::string m_prefix_color : contains the prefix color attributed by the log level, this will give the prefix its color
```

# Default values

```
m_log_level = gw::log::Level::None
m_prefix = defaults_handle.getPrefix(gw::log::Level::None)
m_prefix = defaults_handle.getPrefixColor(gw::log::Level::None)
```

# Methods

## General functions

## Setters

### setText
```
Arguments:
* std::string_view text

Return:
* void

Action:
* sets this->m_text = text
```

### setPrefix
```
Arguments:
* std::string_view prefix

Return:
* void

Action:
* sets this->m_prefix = prefix
```

### setPrefixColor
```
Arguments:
* std::string_view color_code

Return:
* void

Action:
* sets this->m_prefix_color = color_code
```

### setLogLevel
```
Arguments:
* gw::log::Level log_level

Return:
* void

Action:
* sets this->m_log_level = log_level
```

## Getters

### getText
```
Arguments:
* void

Return:
* const std::string_view

Action:
* returns this->m_text
```

### getPrefix
```
Arguments:
* void

Return:
* const std::string_view

Action:
* returns this->m_prefix
```

### getPrefixColor
```
Arguments:
* void

Return:
* const std::string_view

Action:
* returns this->m_prefix_color
```

### getLogLevel
```
Arguments:
* void

Return:
* gw::log::Level

Action:
* returns this->m_log_level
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