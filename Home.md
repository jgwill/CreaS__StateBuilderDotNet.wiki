Welcome to the CreaS__StateBuilderDotNet wiki!


the first feature adds Event handlers and event to the feeded class.
The partial method body can be used to extend.


        public event DiagnoseSuccessEventHandler DiagnoseSuccessEvent;

        public delegate void DiagnoseSuccessEventHandler(object sender, EventArgs e);
        

        
        // -------------DiagnoseSuccess------------
        // --------------------------------
        public void DiagnoseSuccess() {
            context.DiagnoseSuccess();
            this.DiagnoseSuccessEvent(this, new EventArgs());
            this.OnDiagnoseSuccess();
        }
        
        partial void OnDiagnoseSuccess() ;
