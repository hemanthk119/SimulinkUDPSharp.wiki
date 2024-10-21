### Introduction

MATLAB and SimuLink changed our ways to control physical mechanisms using methods to physically model systems, and to control them using digital or analogue techniques. Blocks can be made using MATLAB code or SimuLink primitives, and attached to models and controllers in SimuLink. But if someone wants to offset a part of processing to .NET, for instance the controller of a system, this article describes a method to do it. 

We can transfer SimuLink ‘double’ based vectors over UDP to .NET and also receive those SimuLink signals over UDP from .NET. The context of this article is control a simple plant being run in SimuLink, while using C# as a controller, where the C# program receives sensory inputs and processes to send back actuator outputs over UDP ports.

### UDP Send and Receive in SimuLink

Muxing before sending over UDP and de-muxing the received inputs will enable parallel signal transfer over UDP blocks of SimuLink. Below is an example of a simple hanging bar ‘plant’, connected to be controlled over UDP. The torque over the joint is the input from left side with ‘UDP Receive’ block, and angle of the bar is output and transmitted out of the right through ‘UDP Send’ block, as represented in the diagram below. Other parallel inputs and outputs in the diagram, are just for representational purposes to demonstrate multiple signal muxing at both ends.

[[HangingBarModelImage.png]]

The plant in the simulation looks like this. It is just a base with a bar attached by a revolute joint. We want to control and set its angle, by controlling the torque on the joint. 

[[HangingBarSimulink.png]]

### Connecting C# to SimuLink via SimulinkUDPSharp

The library, [SimulinkUDPSharp](https://nuget.org/packages/SimulinkUDPSharp) provides easy way to exchange information to and from SimuLink over those muxed UDP ports. Add to your project, then follow the below example.

Start by creating a class `SensorInformation.cs` in the project, with the following contents.

```csharp
public class SensorInformation : SimulinkSignalsBase
{
    [SimulinkSignal(0, "Sensor1")]
    public double Sensor1 { get; set; }
        
    [SimulinkSignal(1, "Sensor2")]
    public double Sensor2 { get; set; }

    [SimulinkSignal(2, "Sensor3")]
    public double Sensor3 { get; set; }

    [SimulinkSignal(3, "Sensor4")]
    public double Sensor4 { get; set; }

    [SimulinkSignal(4, "Sensor5")]
    public double Sensor5 { get; set; }

    [SimulinkSignal(5, "Sensor6")]
    public double Sensor6 { get; set; }
}
```

Details to note are the base class and the attribute. Attribute second parameter name must be same as the double property name, all indexes since 0 covered. This class is what signals we are receiving over the UDP port. This will be auto-populated and available. Number of signals needed vary according to the SimuLink project. 

Add a class `ActuatorInformation.cs` with the following contents

```csharp
public class ActuatorInfomation : SimulinkSignalsBase
{
    [SimulinkSignal(0, "T1")]
    public double T1 { get; set; }

    [SimulinkSignal(1, "T1")]
    public double T2 { get; set; }

    [SimulinkSignal(2, "T1")]
    public double T3 { get; set; }

    [SimulinkSignal(3, "T1")]
    public double T4 { get; set; }
}
```

This class should be initialized and populated by code, so that other library classes can transmit it over UDP. 

#### The loop ∞

The entry point to you program could contain the below lines of code. Only four classes from the library are  used to create the loop.

```csharp
SimulinkUDPReader<SensorInformation> sensorUdpReader = new SimulinkUDPReader<SensorInformation>(25000, 12500);
SimulinkUDPWriter<ActuatorInfomation> simulinkUDPWriter = new SimulinkUDPWriter<ActuatorInfomation>(25001, 25002);

sensorUdpReader.UDPReaderPacketReceived += (o, e) =>
{
	var sensor1Val = e.Signals.Sensor1;
	
    // sensors read furthur processing
    // like: Control systems, Complex DSP, etc
    // Place to decide on actuator information
    var applied = 0.3;
    //

    simulinkUDPWriter.SendPacket(new ActuatorInfomation { T1 = applied, T2 = 0.3, T3 = 0.3, T4 = 0.3 });      
};
```

### C# Controller for a Hanging Bar

To write a controller for the hanging bar, we need to understand basics of control systems, but the easiest to use is a PID controller and a simplifier. Lets code it up to make it point at a specific angle. 

```csharp
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        SimulinkUDPReader<SensorInformation> sensorUdpReader = new SimulinkUDPReader<SensorInformation>(25000, 12500);
        SimulinkUDPWriter<ActuatorInfomation> simulinkUDPWriter = new SimulinkUDPWriter<ActuatorInfomation>(25001, 25002);

        sensorUdpReader.UDPReaderPacketReceived += (o, e) =>
        {
            Dispatcher.Invoke(() =>
            {
                this.sensor1.Text = e.Signals.Sensor1.ToString();
                this.sensor2.Text = e.Signals.Sensor2.ToString();
                this.sensor3.Text = e.Signals.Sensor3.ToString();
                this.sensor4.Text = e.Signals.Sensor4.ToString();
                this.sensor5.Text = e.Signals.Sensor5.ToString();
                this.sensor6.Text = e.Signals.Sensor6.ToString();
            });

            // sensors read furthur processing
            // like: Control systems, Complex DSP, etc
            // Place to decide on actuator information
            var error = targetAngle - e.Signals.Sensor1;
            var controlValue = (Kp * error) + (Ki * integralValue) + (Kd * (error - previousError));
            integralValue += error;
            previousError = error;

            var mass = 0.1;
            var torque = mass * (-9.8) * Math.Sin(targetAngle) * 0.5;
            var applied = ((-1) * torque) + controlValue;
            //

            simulinkUDPWriter.SendPacket(new ActuatorInfomation { T1 = applied, T2 = 0.3, T3 = 0.3, T4 = 0.3 });      
        };
    }

    private double previousValue;
    private double previousError;
    private double integralValue;
    private double targetAngle = 0;

    const double Kp = 0.01;
    const double Ki = 0;
    const double Kd = 0.02;

    private void slider_ValueChanged(object sender, RoutedPropertyChangedEventArgs<double> e)
    {
        targetAngle = e.NewValue;
    }
}
```

### Conclusions and Further Development

The latency time between a UDP packet transfer and receive from SimuLink and a running .NET process depends on the quality of network and how often you send out information. Usually the sensor packets are sampled before sending, hence now round trip depends on two things. 

1) Network latency for UDP packets
2) Processing time for the loop ∞

Both of them are negligible due to availability of high speed networks and processors.

Future developments can include adding more data types other than the SimuLink double signal, inspecting for areas of efficiency of API and maybe an API to measure the precise delay of external processing. Please create a PR and sent it my way if you have your own code that might expand this library.

 