[fix qDebug() output](https://forum.qt.io/topic/81430/unable-to-see-the-qdebug-messages-on-console)

### .pro file for qmake 
* `INCLUDEPATH`: specifies the #include directories which should be searched for when compiling the project 
* `HEADERS`: list of headers that are part of your project and that moc might run on 

### QJson 
* Initialize multi-level QJsonObject ([link](https://stackoverflow.com/questions/50647381/qt-jsonobjects-and-initializer-lists-deeper-than-one-level)):
    * ```
      QJsonObject o
      {
          {"x", QJsonObject { {"key", "value"} }}
      };
      ```
* Convert QJsonObject to QString ([link](https://stackoverflow.com/questions/28181627/how-to-convert-a-qjsonobject-to-qstring)):
    * ```
      QJsonDocument doc(jsonObj);  // jsonObj is a populated QJsonObject
      QString jsonStr = doc.toJson(QJsonDocument::Indented);
      ```
* Initialize QJsonDocument from QString: ([link](https://stackoverflow.com/questions/26804660/how-to-initialize-qjsonobject-from-qstring))
    * ```
      QJsonDocument doc = QJsonDocument::fromJson(data.toUtf8());   // data is a QString with json
      ```