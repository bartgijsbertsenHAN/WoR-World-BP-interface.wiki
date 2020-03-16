# Analyse
In de analyse fase wordt het project gepland. Hier wordt gekeken wat het systeem moet kunnen, en waar het systeem uit wordt opgebouwd. Dit kan worden gedaan door klasse- en component diagrammen, maar ook door use case diagrammen.

## Diagrammen
### Use case diagram

```plantuml
@startuml Use case diagram voor de robotarm

title Use case diagram voor de robotarm

:Gebruiker:


package "Robot arm" {
    (Beweeg naar positie)
    (Initialiseer)

}

rectangle {
    (Beweeg robotarm)
    (Kalibreren)

    :Gebruiker: - (Beweeg robotarm)
    :Gebruiker: - (Kalibreren)
}

(Beweeg robotarm) - (Beweeg naar positie)
(Kalibreren) <.. (Initialiseer) : <<include>>



@enduml
```
#### Gedetailleerde use case diagram

```plantuml
@startuml Use case diagram voor de robotarm

title Use case diagram voor de robotarm

:Gebruiker:

package Logger {
    (Log tekst)
    (Log informatie)
    (Log debug)
    (Log waarschuwing)

    (Log tekst) <.. (Log informatie) : <<include>>
    (Log tekst) <.. (Log debug) : <<include>>
    (Log tekst) <.. (Log waarschuwing) : <<include>>
}

rectangle {

    (Servo's kalibreren)
    (Noodstop)
    (Opdracht toevoegen aan wachtrij)
    (Beweeg naar positie in tijd)
    (Beweeg naar //Park//)
    (Beweeg naar //Ready//)
    (Beweeg naar //Straight up//)
    (Initialiseer)

    :Gebruiker: - (Opdracht toevoegen aan wachtrij)
    :Gebruiker: - (Servo's kalibreren)
    :Gebruiker: - (Noodstop)
    
    (Beweeg naar positie in tijd) ..> (Opdracht toevoegen aan wachtrij) : <<include>>
    (Beweeg naar positie in tijd) <.. (Beweeg naar //Park//) : <<extend>>
    (Beweeg naar positie in tijd) <.. (Beweeg naar //Ready//) : <<extend>>
    (Beweeg naar positie in tijd) <.. (Beweeg naar //Straight up//) : <<extend>>
    (Beweeg naar //Park//) ..> (Initialiseer) : <<include>>

    (Servo's kalibreren)  <.. (Initialiseer) : <<include>>
}



@enduml
```
### Component diagram

```plantuml
@startuml Component diagram voor de robotarm

title Component diagram voor de robotarm

skinparam Linetype ortho
skinparam componentStyle uml2

component "Robot arm" as Robotarm
interface ISerial

component "ROS-control-node" as C_ROS {
    component Application
}

component "ROS-driver-node" as D_ROS {
    component Driver
}


interface IROS

Robotarm - ISerial
Driver - IROS
ISerial )-# Driver

IROS )- Application

@enduml
```

**Application:**
De application biedt een interface voor de gebruiker aan om commando's naar de driver te kunnen sturen. De applicatie vertaald de input van de gebruiker naar berichten die de Driver accepteerd.

**Driver:**
De driver vertaald te berichten vanuit de applicatie naar commando's die de robot arm aansturen. Hiernaast zorgt de driver ervoor dat de hardware van de robot arm niet beschadigd kan raken door foutieve commando's.

**Robot arm:**
Dit is de gegeven software die op de hardware van de robot arm draait. Dit is een gegeven en niet ontwikkeld tijdens dit project.

**IROS:**
IROS wordt aangeboden door de Driver. In deze interface zitten de berichten die de Driver nodig heeft om de robot arm aan te sturen.
Deze berichten zijn:
- EmerencyStop: Stopt de huidige beweging van de robot arm stil en het programman accepteerd hierna ook geen nieuwe berichten meer.
- EndProgram: Stopt de executie van het programma op een gecontroleerde manier.
- Config: Past de huidige configuratie aan van de robot arm.
- Move: Beweegt de robot arm naar een nieuwe positie.

Zie hoofdstuk [Messages](#Messages) voor meer informatie over de inhoud van de berichten.

**ISerial:**
De aangeboden interface van de robot arm, hiermee kunnen er commando's naar de robot arm gestuurd worden. De interface beidt toegang tot onderandere de beweging en offset van de vrijheidsgraden, hiernaast biedt deze interface meer functionaliteiten aan welke niet gebruikt worden door de Driver. Verdere informatie over de robot arm en deze overige functionaliteiten kan [hier](www.lynxmotion.com/images/data/lynxmotion_ssc-32u_usb_user_guide.pdf) gevonden worden.

### Domein diagram

```plantuml
@startuml Domein model voor de robotarm

title Domein model voor de robotarm

class "Robot arm" as Robotarm
{
    Vrijheidsgraden
    Bewegingslimieten
}

class Applicatie {
    Motion planner
}

class Configuratiebestand {
    Grenzen van vrijheidsgraden
    Kalibratiewaarden
}

Robotarm - Applicatie
Applicatie - Configuratiebestand

@enduml
```

### Class diagram

```plantuml
@startuml Class diagram voor de robotarm

title Class diagram voor de robotarm

skinparam linetype ortho

package Application {

    interface IRosNode {

    }

    note top
        Dit is de high level interface die 
        aangeroepen wordt via het ROS systeem
    end note

    class MovementService {

    }

    enum LogLevel {
        DEBUG
        INFO
        WARNING
    }

    class Logger {
        + log (text : string, logLevel : LogLevel) : bool
    }

    ' TODO(Gerrit): Add note about mutex lock and that kind of stuff
    

    package Driver {
        interface IDriver {
            + setJointAngle(joint : Joints, degrees : int, speedInPercent : float) : void
            + setTimeToComplete(timeInMs : int) : void
            + sendCommando(isSendingMove : bool) : bool
            + resetQueue() : void
            + getProgressInPercent() : float
            + emergencyStop() : void
            + getMinAngle(joint : Joints) : int
            + getMaxAngle(joint : Joints) : int
        }


        note bottom
            OTHER: De arm is in een niet-gedefinieerde positie
            READY: De arm is in een positie van waar deze snel kan bewegen
            PARK: De arm is in een positie waar deze veilig kan uitschakelen
            STRAIGHT_UP: De arm staat volledig rechtop
        end note

        enum Joints {
            BASE
            SHOULDER
            ELBOW
            WRIST_UP_DOWN
            GRIPPER
            WRIST_ROTATE
        }

        class HighLevelDriver {
            - currentPosition : int[]
            - goalPosition : int[]
        }

        class LowLevelDriver {
            - minPwm : int[]
            - maxPwm : int[]
            - message : string

            + setJointPwm(joint : Joints, pwm : int, speed = 65535 : int) : void
            + setTimeToComplete(timeInMs : int) : void
            + setPositionOffset(joint : Joints, offset : int) : bool
            + sendCommand() : bool
            + resetCommand() : void
            + emergencyStop() : void
            + getMinPwm(joint : Joints) : int
            + getMaxPwm(joint : Joints) : int
        }

        RobotArmPosition "- currentRobotArmPosition" - HighLevelDriver
        HighLevelDriver - "- currentRobotArmState" RobotArmStates
        IDriver <|-- HighLevelDriver
        HighLevelDriver --> "- lowLevelDriver" LowLevelDriver
        HighLevelDriver .> Joints
        LowLevelDriver .> Joints
    }

    IRosNode --> "- service" MovementService
    IRosNode -> "- Driver" IDriver
    Logger -> "- currentLogLevel" LogLevel 
}

@enduml
```

### Protocol state diagram

```plantuml
@startuml

title Protocol state machine for the robot arm driver\n

mainframe <b>stm</b> Robot arm {protocol}

[*] --> DefaultPosition 

DefaultPosition --> Idle : [Initialiseren klaar & arm in start positie]
Idle --> DefaultPosition : [Nieuwe configuratie | Einde programma] 
Move --> DefaultPosition : [Einde programma] 
Idle --> Move : [Valide commando ontvangen]\n\
[Arm in positie]
Move --> Idle : [Arm in positie]

Idle --> EmergencyStop : [Emergency stop command received]
Move --> EmergencyStop : [Emergency stop command received]



EmergencyStop --> [*]

@enduml
```

De bovenstaande diagram beschrijft de toestand van de robot arm zoals te zien vanaf buitenaf.

**DefaultPosition:**
Positie van de robot arm bij het instellen van de configuratie en afsluiten van het systeem. Gaat altijd naar Idle nieuwe configuratie is verwerkt.

**Idle:**
De arm is klaar met bewegen, de arm verwerkt nieuwe berichten wanneer deze binnen komen. Ook kan er een nieuwe configuratie worden ingesteld.

**Move:**
Er is een valide commando ontvangen en de arm begint met bewegen. Wanneer de arm in de gewenste positie is aangekomen gaat deze terug naar de Idle toestand. Indien er een nieuwe configuratie wordt ontvangen tijdens het bewegen gaat de toestand over naar configuratie.

**EmergencyStop:**
De robot is gestopt met bewegen en kan niet langer nieuwe commando's ontvangen. Deze staat wordt geactiveerd door een Emergency stop commando. 


### State diagram

```plantuml
@startuml

title State machine for the robot arm driver\n

' skinparam linetype ortho

mainframe <b>stm</b> Robot arm

Configure : Entry : getNewConfig()
Configure : Do : setNewConfig()
Configure : Exit : setToInitPos()

Move : Do : moveToNextPos()

EmergencyStop : Entry : emergencyStop()

End : Entry : setToInitPos()
End : Do : moveToNextPos()


[*] --> Configure

note right of Configure
    * Stuur configuratiewaarden voor de assen op
end note

Configure --> Idle : ConfigSet
Idle --> Configure : Message = NewConfig

Idle --> Move : Message = NewMove
Move --> Move : Message = NewMove
Move --> Idle : Arm = TargetPos
Move --> Configure : Message = NewConfig

Idle --> End : Message = EndProgram
Move --> End : Message = EndProgram

Idle -> EmergencyStop : Message = EmergencyStop
Move -> EmergencyStop : Message = EmergencyStop

End --> [*]
EmergencyStop --> [*]

@enduml
```

**Configure:**
Begin toestand van het programma. De vooraf opgeslagen configuratie wordt hier ingeladen en gestuurd naar de robot arm. Hierna zal de arm worden verplaatst naar de park positie met een halve snelheid. Wanneer er een nieuwe configuratie binnenkomt komt wordt de toestand opnieuw binnen gegaan. Mocht het voorkomen dat de robot arm spanning verliest, kan met deze toestand de configuratie weer worden hersteld.

**Idle:**
Wanneer de arm klaar is met bewegen zal deze in de Idle toestand verkeren, de arm onderneemd geen verdere acties. Er wordt gewacht tot er een nieuw commando wordt ontvangen. Dit mag zowel een move als configuratie commando zijn.

**Move:**
Bij een nieuw move commando komt het programma in deze toestand. Move beweegd de robot arm naar de nieuwe positie. Wanneer de arm in de vereiste positie is aangekomen zal het programma terug vallen in de Idle toestand.
Bij een nieuwe move zal de arm opnieuw beginnen met de Move toestand. Bij een nieuwe configuratie zal de beweging stoppen en zal er een overgang plaats vinden naar de Configure toestand.

**EmergencyStop:**
Het programma benaderd deze toestand wanneer een emergency stop commando wordt ontvangen. De arm wordt per direct stil gezet in zijn huidige positie. Hierna zal de arm ook geen nieuwe commando's meer kunnen ontvangen. Deze toestand is bedoelt voor noodgevallen.

**End:**
Om het programma te stoppen kan er een end program commando worden aangeroepen. Het programma zal dan deze toestand binnen gaan. In deze toestand zal de robot arm terug gaan naar de park positie met een halve snelheid.

## Messages

### EmergencyStop & EndProgram
EmengencyStop en EndProgram zijn lege messages, een `std_msgs::Empty` uit de ROS bibliotheek. Hiervoor is gekozen omdat deze berichten geen inhoud nodig hebben. De berichten zelf werken als een trigger voor de Driver.

### Config_arm
Om de configuratie te kunnen instellen wordt dit bericht gebruikt. Het bericht bestaat uit een request en response wat het een service maakt. Voor het gebruik in code van het config_arm bericht moet er `Driver::` voor `config_arm` staan, omdat config_arm bij de Driver package hoort. De request bestaat uit twee arrays. De eerste is een order, hierin staat de volgorde van assen in de andere arrays. De assen zijn gekenmerkt met behulp van een enum. De tweede is een array met de configuratie offsets in graden, deze offsets zijn getallen tussen de -15 en 15. Als response wordt er een boolean array gegeven met daarin `True` voor alle assen die zijn gelukt.

### Control_arm
Voor een nieuwe beweging wordt er gebruik gemaakt van het control_arm bericht. Control_arm bevindt zich in de Driver package wat maakt dat er `Driver::` gebruikt moet worden in code voor gebruik van control_arm. Het bericht is een service wat betekend dat deze bestaat uit twee onderdelen, een request en response. De request bevat een order array, hierin staat volgorde van assen gekenmerkt met een enum. De order wordt gebruikt voor de andere array in het bericht. Array angles bevat de nieuwe positie van de as in graden. Array speeds bevat de snelheid waarin de nieuwe positie gemaakt moet worden in uS. Time geeft de tijd aan waarin de volledige beweging gemaakt moet worden in mS. De response bevat een boolean array met daarin `True` voor alle assen waarvoor de beweging mogelijk is.