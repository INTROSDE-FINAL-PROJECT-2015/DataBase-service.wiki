
**WSDL's file uri:** https://stark-fortress-2351.herokuapp.com/ws/people?wsdl

##### Soap Services:

+ **readPersonList()**

Example Request:

```
<Envelope xmlns="http://schemas.xmlsoap.org/soap/envelope/">
    <Body>
        <readPersonList xmlns="http://ws.introsde/"/>
    </Body>
</Envelope>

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

