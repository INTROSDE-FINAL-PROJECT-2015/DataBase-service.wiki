
**WSDL's file uri:** https://stark-fortress-2351.herokuapp.com/ws/people?wsdl

##### Soap Services:


**savePersonMeasure(int idPerson, Measure m)**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <savePersonMeasure xmlns="http://ws.introsde/">
            <arg0 xmlns="">1</arg0>
            <!-- Optional -->
            <arg1 xmlns="">
                <dateRegistered></dateRegistered>
                <idMeasureHistory></idMeasureHistory>
                <!-- Optional -->
                <measureDefinition>
                    <idMeasureDefinition>1</idMeasureDefinition>
                    <measureType>height</measureType>
                    <measureValueType>integer</measureValueType>
                </measureDefinition>
                <measureValue>177</measureValue>
            </arg1>
        </savePersonMeasure>
    </Body>
</Envelope>
```

Return:

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:savePersonMeasureResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <dateRegistered>2016-02-09T21:02:26.113Z</dateRegistered>
                <idMeasureHistory>40</idMeasureHistory>
                <measureDefinition>
                    <idMeasureDefinition>1</idMeasureDefinition>
                    <measureType>height</measureType>
                    <measureValueType>integer</measureValueType>
                </measureDefinition>
                <measureValue>177</measureValue>
            </return>
        </ns2:savePersonMeasureResponse>
    </S:Body>
</S:Envelope>

```

**saveGoal(Goal g)**

Example request:

```
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <saveGoal xmlns="http://ws.introsde/">
            <arg0 xmlns="">
                <idGoal></idGoal>
                <idMeasureDefinition>2</idMeasureDefinition>
                <idPerson>2</idPerson>
            </arg0>
        </saveGoal>
    </Body>
</Envelope>
```

Response

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:saveGoalResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <idGoal>5</idGoal>
                <idMeasureDefinition>2</idMeasureDefinition>
                <idPerson>2</idPerson>
                <measureDefinition>
                    <idMeasureDefinition>2</idMeasureDefinition>
                    <measureType>weight</measureType>
                    <measureValueType>double</measureValueType>
                </measureDefinition>
                <operator>lt</operator>
                <reachDate></reachDate>
                <value>66</value>
            </return>
        </ns2:saveGoalResponse>
    </S:Body>
</S:Envelope>
```

**updateDailyGoal(DailyGoal dailyGoal)**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <updateDailyGoal xmlns="http://ws.introsde/">
            <arg0 xmlns="">
                <idGoal>7</idGoal>
                <idPerson>1</idPerson>
                <question>Did you run?</question>
                <value>F</value>
            </arg0>
        </updateDailyGoal>
    </Body>
</Envelope>
```
Response:

```
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:updateDailyGoalResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <idGoal>7</idGoal>
                <idPerson>1</idPerson>
                <question>Did you run?</question>
                <value>F</value>
            </return>
        </ns2:updateDailyGoalResponse>
    </S:Body>
</S:Envelope>
```

**deleteGoal(int idGoal)**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <deleteGoal xmlns="http://ws.introsde/">
            <arg0 xmlns="">3</arg0>
        </deleteGoal>
    </Body>
</Envelope>
```

Return:

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:deleteGoalResponse xmlns:ns2="http://ws.introsde/"/>
    </S:Body>
</S:Envelope>
```

**deleteDailyGoal(int idDailyGoal)**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <deleteDailyGoal xmlns="http://ws.introsde/">
            <arg0 xmlns="">11</arg0>
        </deleteDailyGoal>
    </Body>
</Envelope>
```

Resturn:

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:deleteDailyGoalResponse xmlns:ns2="http://ws.introsde/"/>
    </S:Body>
</S:Envelope>
```

Return:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <deleteDailyGoal xmlns="http://ws.introsde/">
            <arg0 xmlns="">1</arg0>
        </deleteDailyGoal>
    </Body>
</Envelope>
```
**createPersonDailyGoal(int idPerson,DailyGoal dailyGoal)**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <createPersonDailyGoal xmlns="http://ws.introsde/">
            <arg0 xmlns="">1</arg0>
            <!-- Optional -->
            <arg1 xmlns="">
                <question>Did you run?</question>
                <value>F</value>
            </arg1>
        </createPersonDailyGoal>
    </Body>
</Envelope>
```

Response:

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:createPersonDailyGoalResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <idGoal>11</idGoal>
                <idPerson>1</idPerson>
                <question>Did you play tennis?</question>
                <value>F</value>
            </return>
        </ns2:createPersonDailyGoalResponse>
    </S:Body>
</S:Envelope>
```

**getPersonDailyGoals(int idPerson)**

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <getPersonDailyGoals xmlns="http://ws.introsde/">
            <arg0 xmlns="">1</arg0>
        </getPersonDailyGoals>
    </Body>
</Envelope>
```

Return:

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:getPersonDailyGoalsResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <idGoal>4</idGoal>
                <idPerson>1</idPerson>
                <question>Did You eat Mandarinas ?</question>
            </return>
            <return>
                <idGoal>5</idGoal>
                <idPerson>1</idPerson>
                <question>Did You eat Bananas ?</question>
            </return>
            <return>
                <idGoal>7</idGoal>
                <idPerson>1</idPerson>
                <question>Did You do run?</question>
            </return>
        </ns2:getPersonDailyGoalsResponse>
    </S:Body>
</S:Envelope>
```
**getPersonGoals(int idPerson)**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <getPersonGoals xmlns="http://ws.introsde/">
            <arg0 xmlns="">1</arg0>
        </getPersonGoals>
    </Body>
</Envelope>
```

Return:

```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:getPersonGoalsResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <idGoal>1</idGoal>
                <idMeasureDefinition>2</idMeasureDefinition>
                <idPerson>1</idPerson>
                <measureDefinition>
                    <idMeasureDefinition>2</idMeasureDefinition>
                    <measureType>weight</measureType>
                    <measureValueType>double</measureValueType>
                </measureDefinition>
                <operator>lt</operator>
                <reachDate>F</reachDate>
                <value>77</value>
            </return>
            <return>
                <idGoal>2</idGoal>
                <idMeasureDefinition>4</idMeasureDefinition>
                <idPerson>1</idPerson>
                <measureDefinition>
                    <idMeasureDefinition>4</idMeasureDefinition>
                    <measureType>hrate</measureType>
                    <measureValueType>integer</measureValueType>
                </measureDefinition>
                <operator>lt</operator>
                <reachDate>F</reachDate>
                <value>60</value>
            </return>
            <return>
                <idGoal>3</idGoal>
                <idMeasureDefinition>5</idMeasureDefinition>
                <idPerson>1</idPerson>
                <measureDefinition>
                    <idMeasureDefinition>5</idMeasureDefinition>
                    <measureType>pressureMax</measureType>
                    <measureValueType>integer</measureValueType>
                </measureDefinition>
                <operator>lt</operator>
                <reachDate>F</reachDate>
                <value>120</value>
            </return>
            <return>
                <idGoal>4</idGoal>
                <idMeasureDefinition>5</idMeasureDefinition>
                <idPerson>1</idPerson>
                <measureDefinition>
                    <idMeasureDefinition>5</idMeasureDefinition>
                    <measureType>pressureMax</measureType>
                    <measureValueType>integer</measureValueType>
                </measureDefinition>
                <operator>gt</operator>
                <reachDate>F</reachDate>
                <value>90</value>
            </return>
        </ns2:getPersonGoalsResponse>
    </S:Body>
</S:Envelope>
```

**readMeasureTypes()**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <readMeasureTypes xmlns="http://ws.introsde/"/>
    </Body>
</Envelope>
```

Return:

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:readMeasureTypesResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <idMeasureDefinition>1</idMeasureDefinition>
                <measureType>height</measureType>
                <measureValueType>integer</measureValueType>
            </return>
            <return>
                <idMeasureDefinition>2</idMeasureDefinition>
                <measureType>weight</measureType>
                <measureValueType>double</measureValueType>
            </return>
            <return>
                <idMeasureDefinition>3</idMeasureDefinition>
                <measureType>bmi</measureType>
                <measureValueType>double</measureValueType>
            </return>
            <return>
                <idMeasureDefinition>4</idMeasureDefinition>
                <measureType>hrate</measureType>
                <measureValueType>integer</measureValueType>
            </return>
            <return>
                <idMeasureDefinition>5</idMeasureDefinition>
                <measureType>pressureMax</measureType>
                <measureValueType>integer</measureValueType>
            </return>
            <return>
                <idMeasureDefinition>6</idMeasureDefinition>
                <measureType>pressureMin</measureType>
                <measureValueType>integer</measureValueType>
            </return>
        </ns2:readMeasureTypesResponse>
    </S:Body>
</S:Envelope>
```

**readPersonHistory(int idPerson,String measureName)**

Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <readPersonHistory xmlns="http://ws.introsde/">
            <arg0 xmlns="">1</arg0>
            <arg1 xmlns="">height</arg1>
        </readPersonHistory>
    </Body>
</Envelope>
```

Return:

```xml

<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:readPersonHistoryResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <dateRegistered>1995-06-12T00:00:00Z</dateRegistered>
                <idMeasureHistory>1</idMeasureHistory>
                <measureDefinition>
                    <idMeasureDefinition>1</idMeasureDefinition>
                    <measureType>height</measureType>
                    <measureValueType>integer</measureValueType>
                </measureDefinition>
                <measureValue>55</measureValue>
            </return>
            <return>
                <dateRegistered>1996-06-12T00:00:00Z</dateRegistered>
                <idMeasureHistory>2</idMeasureHistory>
                <measureDefinition>
                    <idMeasureDefinition>1</idMeasureDefinition>
                    <measureType>height</measureType>
                    <measureValueType>integer</measureValueType>
                </measureDefinition>
                <measureValue>110</measureValue>
            </return>
            <return>
                <dateRegistered>1997-06-12T00:00:00Z</dateRegistered>
                <idMeasureHistory>3</idMeasureHistory>
                <measureDefinition>
                    <idMeasureDefinition>1</idMeasureDefinition>
                    <measureType>height</measureType>
                    <measureValueType>integer</measureValueType>
                </measureDefinition>
                <measureValue>140</measureValue>
            </return>
        </ns2:readPersonHistoryResponse>
    </S:Body>
</S:Envelope>
```

+ **readPersonList()**


Example Request:

```xml
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <readPersonList xmlns="http://ws.introsde/"/>
    </Body>
</Envelope>

```

Returns:

```xml
<?xml version="1.0" ?>
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
    <S:Body>
        <ns2:readPersonListResponse xmlns:ns2="http://ws.introsde/">
            <return>
                <birthday>1992-12-29T23:00:00Z</birthday>
                <currentHealth>
                    <dateRegistered>1997-06-12T00:00:00Z</dateRegistered>
                    <measureDefinition>
                        <idMeasureDefinition>1</idMeasureDefinition>
                        <measureType>height</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureType>height</measureType>
                    <measureValue>140</measureValue>
                    <measureValueType>integer</measureValueType>
                </currentHealth>
                <currentHealth>
                    <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureType>weight</measureType>
                    <measureValue>78</measureValue>
                    <measureValueType>double</measureValueType>
                </currentHealth>
                <currentHealth>
                    <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                    <measureDefinition>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <measureType>hrate</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureType>hrate</measureType>
                    <measureValue>55</measureValue>
                    <measureValueType>integer</measureValueType>
                </currentHealth>
                <currentHealth>
                    <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureType>pressureMax</measureType>
                    <measureValue>99</measureValue>
                    <measureValueType>integer</measureValueType>
                </currentHealth>
                <dailyGoals>
                    <idGoal>3</idGoal>
                    <idPerson>1</idPerson>
                    <question>did_you_do_at_least_the_half_of_all_exercises?</question>
                    <value>F</value>
                </dailyGoals>
                <dailyGoals>
                    <idGoal>4</idGoal>
                    <idPerson>1</idPerson>
                    <question>Did You eat Mandarinas ?</question>
                </dailyGoals>
                <dailyGoals>
                    <idGoal>5</idGoal>
                    <idPerson>1</idPerson>
                    <question>Did You eat Bananas ?</question>
                </dailyGoals>
                <dailyGoals>
                    <idGoal>7</idGoal>
                    <idPerson>1</idPerson>
                    <question>Did You do run?</question>
                </dailyGoals>
                <firstname>Andrea</firstname>
                <goals>
                    <idGoal>1</idGoal>
                    <idMeasureDefinition>2</idMeasureDefinition>
                    <idPerson>1</idPerson>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <operator>lt</operator>
                    <reachDate>F</reachDate>
                    <value>77</value>
                </goals>
                <goals>
                    <idGoal>2</idGoal>
                    <idMeasureDefinition>4</idMeasureDefinition>
                    <idPerson>1</idPerson>
                    <measureDefinition>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <measureType>hrate</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <operator>lt</operator>
                    <reachDate>F</reachDate>
                    <value>60</value>
                </goals>
                <goals>
                    <idGoal>3</idGoal>
                    <idMeasureDefinition>5</idMeasureDefinition>
                    <idPerson>1</idPerson>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <operator>lt</operator>
                    <reachDate>F</reachDate>
                    <value>120</value>
                </goals>
                <goals>
                    <idGoal>4</idGoal>
                    <idMeasureDefinition>5</idMeasureDefinition>
                    <idPerson>1</idPerson>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <operator>gt</operator>
                    <reachDate>F</reachDate>
                    <value>90</value>
                </goals>
                <idPerson>1</idPerson>
                <lastname>galloni</lastname>
                <measure>
                    <dateRegistered>1995-06-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>1</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>1</idMeasureDefinition>
                        <measureType>height</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>55</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1996-06-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>2</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>1</idMeasureDefinition>
                        <measureType>height</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>110</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1997-06-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>3</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>1</idMeasureDefinition>
                        <measureType>height</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>140</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1995-01-11T00:00:00Z</dateRegistered>
                    <idMeasureHistory>4</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>20</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1996-03-11T00:00:00Z</dateRegistered>
                    <idMeasureHistory>5</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>35</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1997-03-10T00:00:00Z</dateRegistered>
                    <idMeasureHistory>6</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>67</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>13</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>55</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>14</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>yes</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>15</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <measureType>hrate</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>yes</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>16</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>yes</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>17</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>yes</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>18</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>yes</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>19</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>66</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>20</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <measureType>hrate</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>70</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>21</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>99</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>22</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>120</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>23</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>88</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>24</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <measureType>hrate</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>55</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>25</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>990</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>26</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>99</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>27</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>99</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>28</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <measureType>hrate</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>70</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>29</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>120</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>30</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>120</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>31</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>89</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>32</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <measureType>hrate</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>50</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>33</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>89</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-07T23:00:00Z</dateRegistered>
                    <idMeasureHistory>34</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>89</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                    <idMeasureHistory>35</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>69</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                    <idMeasureHistory>36</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>78</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                    <idMeasureHistory>37</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <measureType>hrate</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>55</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                    <idMeasureHistory>38</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>89</measureValue>
                </measure>
                <measure>
                    <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                    <idMeasureHistory>39</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>5</idMeasureDefinition>
                        <measureType>pressureMax</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>99</measureValue>
                </measure>
            </return>
            <return>
                <birthday>1986-07-03T00:00:00Z</birthday>
                <currentHealth>
                    <dateRegistered>1999-12-12T00:00:00Z</dateRegistered>
                    <measureDefinition>
                        <idMeasureDefinition>1</idMeasureDefinition>
                        <measureType>height</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureType>height</measureType>
                    <measureValue>770</measureValue>
                    <measureValueType>integer</measureValueType>
                </currentHealth>
                <currentHealth>
                    <dateRegistered>1998-12-12T00:00:00Z</dateRegistered>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureType>weight</measureType>
                    <measureValue>77</measureValue>
                    <measureValueType>double</measureValueType>
                </currentHealth>
                <firstname>Edoardo</firstname>
                <idPerson>2</idPerson>
                <lastname>galloni</lastname>
                <measure>
                    <dateRegistered>1997-12-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>7</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>1</idMeasureDefinition>
                        <measureType>height</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>220</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1998-12-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>8</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>1</idMeasureDefinition>
                        <measureType>height</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>330</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1999-12-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>9</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>1</idMeasureDefinition>
                        <measureType>height</measureType>
                        <measureValueType>integer</measureValueType>
                    </measureDefinition>
                    <measureValue>770</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1997-12-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>10</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>22</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1998-12-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>11</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>33</measureValue>
                </measure>
                <measure>
                    <dateRegistered>1997-06-12T00:00:00Z</dateRegistered>
                    <idMeasureHistory>12</idMeasureHistory>
                    <measureDefinition>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <measureType>weight</measureType>
                        <measureValueType>double</measureValueType>
                    </measureDefinition>
                    <measureValue>77</measureValue>
                </measure>
            </return>
            <return>
                <birthday>1954-07-12T00:00:00Z</birthday>
                <firstname>Guido</firstname>
                <idPerson>3</idPerson>
                <lastname>galloni</lastname>
            </return>
            <return>
                <birthday>1994-06-12T00:00:00Z</birthday>
                <firstname>Giacomo</firstname>
                <idPerson>4</idPerson>
                <lastname>Mene</lastname>
            </return>
        </ns2:readPersonListResponse>
    </S:Body>
</S:Envelope>
```

+ **readPerson()**

Example Request:
```xml
    <Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
        <Body>
            <readPerson xmlns="http://ws.introsde/">
                <arg0 xmlns="">[int]</arg0>
            </readPerson>
        </Body>
    </Envelope>
```
Returns:
```xml
    <?xml version="1.0" ?>
    <S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
        <S:Body>
            <ns2:readPersonResponse xmlns:ns2="http://ws.introsde/">
                <return>
                    <idPerson>1</idPerson>
                    <firstname>Andrea</firstname>
                    <lastname>galloni</lastname>
                    <birthday>1992-12-29T23:00:00Z</birthday>
                    <currentHealth>
                        <dateRegistered>1997-06-12T00:00:00Z</dateRegistered>
                        <measureDefinition>
                            <idMeasureDefinition>1</idMeasureDefinition>
                            <measureType>height</measureType>
                            <measureValueType>integer</measureValueType>
                        </measureDefinition>
                        <measureType>height</measureType>
                        <measureValue>140</measureValue>
                        <measureValueType>integer</measureValueType>
                    </currentHealth>
                    <currentHealth>
                        <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                        <measureDefinition>
                            <idMeasureDefinition>2</idMeasureDefinition>
                            <measureType>weight</measureType>
                            <measureValueType>double</measureValueType>
                        </measureDefinition>
                        <measureType>weight</measureType>
                        <measureValue>78</measureValue>
                        <measureValueType>double</measureValueType>
                    </currentHealth>
                    <currentHealth>
                        <dateRegistered>2016-02-09T00:00:00Z</dateRegistered>
                        <measureDefinition>
                            <idMeasureDefinition>4</idMeasureDefinition>
                            <measureType>hrate</measureType>
                            <measureValueType>integer</measureValueType>
                        </measureDefinition>
                        <measureType>hrate</measureType>
                        <measureValue>55</measureValue>
                        <measureValueType>integer</measureValueType>
                    </currentHealth>
                    <dailyGoals>
                        <idGoal>3</idGoal>
                        <idPerson>1</idPerson>
                        <question>Did you do at least the half of all exercises?</question>
                        <value>F</value>
                    </dailyGoals>
                    <dailyGoals>
                        <idGoal>4</idGoal>
                        <idPerson>1</idPerson>
                        <question>Did You eat Vegetables?</question>
                    </dailyGoals>
                    <goals>
                        <idGoal>1</idGoal>
                        <idMeasureDefinition>2</idMeasureDefinition>
                        <idPerson>1</idPerson>
                        <measureDefinition>
                            <idMeasureDefinition>2</idMeasureDefinition>
                            <measureType>weight</measureType>
                            <measureValueType>double</measureValueType>
                        </measureDefinition>
                        <operator>lt</operator>
                        <reachDate>F</reachDate>
                        <value>77</value>
                    </goals>
                    <goals>
                        <idGoal>2</idGoal>
                        <idMeasureDefinition>4</idMeasureDefinition>
                        <idPerson>1</idPerson>
                        <measureDefinition>
                            <idMeasureDefinition>4</idMeasureDefinition>
                            <measureType>hrate</measureType>
                            <measureValueType>integer</measureValueType>
                        </measureDefinition>
                        <operator>lt</operator>
                        <reachDate>F</reachDate>
                        <value>60</value>
                    </goals>
                    <measure>
                        <dateRegistered>1997-06-12T00:00:00Z</dateRegistered>
                        <idMeasureHistory>3</idMeasureHistory>
                        <measureDefinition>
                            <idMeasureDefinition>1</idMeasureDefinition>
                            <measureType>height</measureType>
                            <measureValueType>integer</measureValueType>
                        </measureDefinition>
                        <measureValue>140</measureValue>
                    </measure>
                    <measure>
                        <dateRegistered>1995-01-11T00:00:00Z</dateRegistered>
                        <idMeasureHistory>4</idMeasureHistory>
                        <measureDefinition>
                            <idMeasureDefinition>2</idMeasureDefinition>
                            <measureType>weight</measureType>
                            <measureValueType>double</measureValueType>
                        </measureDefinition>
                        <measureValue>20</measureValue>
                    </measure>
                    <measure>
                        <dateRegistered>1996-03-11T00:00:00Z</dateRegistered>
                        <idMeasureHistory>5</idMeasureHistory>
                        <measureDefinition>
                            <idMeasureDefinition>2</idMeasureDefinition>
                            <measureType>weight</measureType>
                            <measureValueType>double</measureValueType>
                        </measureDefinition>
                        <measureValue>35</measureValue>
                    </measure>
                </return>
            </ns2:readPersonResponse>
        </S:Body>
    </S:Envelope>
```

**
