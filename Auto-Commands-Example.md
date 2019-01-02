Auto Commands Example:
```xml

    > Example of autorestart scheduled (DONT COPY THIS LINE)

    <AutoCommand>
      <Enabled>true</Enabled>
      <Name>AutoRestartScheduled12:00</Name>
      <ScheduledTime>11:58:00</ScheduledTime>
      <Interval>00:00:00</Interval>
      <DayOfWeek>All</DayOfWeek>
      <Steps>
        <CommandStep>
          <Delay>00:01:00</Delay>
          <Command>!say Server restarts in 2 minutes.</Command>
        </CommandStep>
        <CommandStep>
          <Delay>00:01:00</Delay>
          <Command>!say Server restarts in 1 minute.</Command>
        </CommandStep>
        <CommandStep>
          <Delay>00:00:00</Delay>
          <Command>!restart</Command>
        </CommandStep>
      </Steps>
    </AutoCommand>

    > Example of Loop messages (DONT COPY THIS LINE)

    <AutoCommand>
      <Enabled>true</Enabled>
      <Name>Messages</Name>
      <ScheduledTime>00:00:00</ScheduledTime>
      <Interval>00:04:00</Interval>
      <DayOfWeek>All</DayOfWeek>
      <Steps>        
        <CommandStep>
          <Delay>00:04:00</Delay>
          <Command>!say Use /help to see what commands you can use.</Command>
        </CommandStep>               
        <CommandStep>
          <Delay>00:04:00</Delay>
          <Command>!say Use !grids list to get your grids GPS locations.</Command>
        </CommandStep>      
      </Steps>
    </AutoCommand>

    