Welcome to the CreaS__StateBuilderDotNet wiki!


the first feature adds Event handlers and event to the feeded class.


        public event DiagnoseSuccessEventHandler DiagnoseSuccessEvent;

        public delegate void DiagnoseSuccessEventHandler(object sender, EventArgs e);
        
//this is called within the feeded event
            this.OnDiagnoseSuccess();