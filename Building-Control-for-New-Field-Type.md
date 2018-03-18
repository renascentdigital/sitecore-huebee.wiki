
```
using Sitecore;
using Sitecore.Diagnostics;
using System;
using System.Web;
using System.Web.UI.HtmlControls;

public class ColorPickerField : Sitecore.Web.UI.HtmlControls.Control
{
    private readonly string _profile = "Basic";

    public string Source
    {
        get { return StringUtil.GetString(ViewState["Source"]); }
        set {
            Assert.ArgumentNotNull(value, "value");
            ViewState["Source"] = value;
        }
    }

    protected override void OnLoad(EventArgs e) 
    {
        if(!Sitecore.Context.ClientPage.IsEvent)
        {
            var sourceVals = HttpUtility.ParseQueryString(Source);
            var wrapper = new HtmlGenericControl { TagName = "div", };

            Controls.Add(wrapper);
        } else {
            var value = Context.Request.Form[$"picker-{ID}"] ?? "";
            Sitecore.Context.ClientPage.Modified = Value != value;

            if(value != null && value != Value)
                Value = value;
        }
        base.OnLoad(e);
    }
}
```