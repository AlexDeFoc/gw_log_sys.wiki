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

### LoggerConfig

Description: used to store values for Logger members in one place

#### Members

* `std::string` text
* `gw::log::LogLevel` log_level
* `bool` should_color_log_level_message