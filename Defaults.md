# Private members

```
std::mutex m_mutex : used to make methods thread safe

std::string m_prefix_none : contains the literal string
std::string m_prefix_info : contains the literal string
std::string m_prefix_warning : contains the literal string
std::string m_prefix_error : contains the literal string
std::string m_prefix_debug : contains the literal string

std::string m_prefix_color_none : contains the literal string
std::string m_prefix_color_info : contains the literal string
std::string m_prefix_color_warning : contains the literal string
std::string m_prefix_color_error : contains the literal string
std::string m_prefix_color_debug : contains the literal string
```

# Code examples

## Changing default prefix

```
gw::log::Defaults::Handle& defaults_handle = gw::log::Defaults::getHandle();

defaults_handle.setPrefix(gw::log::Level::Info, "[info]"); // this will change all instances of the prefix used by the info log level
```
# Default values

```
m_prefix_none{};
m_prefix_info{"[INFO]"};
m_prefix_warning{"[WARNING]"};
m_prefix_error{"[ERROR]"};
m_prefix_debug{"[DEBUG]"};

m_prefix_color_none{"\x1b[37m"};
m_prefix_color_info{"\x1b[37m"};
m_prefix_color_warning{"\x1b[33m"};
m_prefix_color_error{"\x1b[31m"};
m_prefix_color_debug{"\x1b[35m"};
```

# Singleton support

```
* gw::log::Defaults::getHandle() : used to get a handle reference
```

# Methods

## Setters

### setPrefix
```
Arguments:
* gw::log::Level log_level
* std::string_view new_prefix

Return:
* void

Action:
* sets the appropriate log level prefix = new_prefix
```

### setPrefixColor
```
Arguments:
* gw::log::Level log_level
* std::string_view new_prefix_color

Return:
* void

Action:
* sets the appropriate log level prefix color = new_prefix_color
```

## Getters

### getPrefix
```
Arguments:
* void

Return:
* const std::string_view

Action:
* returns the appropriate log level prefix
```

### getPrefixColor
```
Arguments:
* void

Return:
* const std::string_view

Action:
* returns the appropriate log level prefix color
```