# Form
Forms are way to make UI in the game. Below you can find how to build and send each type of forms. Every form is sent with ```player.SendForm(form, formAction)``` and need to have action void ```void formAction(Player player, string response)``` that will get called when player submitted form.

## CustomForm()
CustomForm example with all possible components.
More information about components usage and features you can find in [Form Components](https://github.com/TeamDeamonMC/DaemonMC/wiki/Plugin-API-(Methods)#form-components) selection
```
var form = new CustomForm();
form.Title = "Form title";
form.Content.Add(new Label("label test"));
form.Content.Add(new Dropdown("dropdown test", new List<string>() { "option1", "option2" }, "option1"));
form.Content.Add(new Input("input test", "username", "steve11"));
form.Content.Add(new Slider("slider test", 0, 10, 2));
form.Content.Add(new StepSlider("step slider test", new List<string>() { "value1", "value2", "value3", "value4" }, "value2"));
form.Content.Add(new Toggle("toggle test", true));
player.SendForm(form, formAction);
```

![customform](https://github.com/user-attachments/assets/9379c200-f2c3-4238-9c4f-0327a6ed3ac9)

To access this form values you will need to deserialize received data that in this case is string[]; And now you can access every data field. Data field count is starting from first added component labels including. Example is showing how to access data from this custom form example.
```
private void formAction(Player player, string response)
{
    var data = JsonConvert.DeserializeObject<string[]>(response); //we need to convert data to string array

    Log.debug(data[0]); //first content added so this output is "label test"
    Log.debug(data[1]); //here we got "option1" or "option2" depens on what was choosen
    Log.debug(data[2]); //"steve11" or anything that was typed in
    Log.debug(data[3]); //"1" to "10" - slider value
    Log.debug(data[4]); // "value1" to "value4" - value where slider was set on
    Log.debug(data[5]); //"true" or "false"
}
```

## ModalForm()
Modal form is simplest form type. It supports two buttons.
```
var form = new ModalForm();
form.Title = "Form title";
form.Content = "Form text";
form.Button1 = "yes";
form.Button2 = "no";
player.SendForm(form, formAction);
```

![modalform](https://github.com/user-attachments/assets/9092763b-84e6-4c49-947d-f94059e116b3)

In action you will get button title that player clicked on.
```
private void formAction(Player player, string response)
{
    Log.debug(response); //this can be "yes" or "no"
}
```

## SimpleForm()
Simple form can contain multiple buttons.
```
var form = new SimpleForm();
form.Title = "Form title";
form.Content = "Form text";
form.Buttons = new List<Button>() { new Button("simple button"), new Button("button with pic", "textures/items/apple"), new Button("button with external pic", "https://imagesiteabcd.aa/image.png") };
player.SendForm(form, formAction);
```

![simpleform](https://github.com/user-attachments/assets/2f957347-6e11-4f13-b78f-5e5b0e192ffa)

In action you will get data that button title that player clicked on.
```
private void formAction(Player player, string response)
{
    Log.debug(response); //this can be "simple button", "button with pic" or button with external pic"
}
```
