Welcome to the CreaS  wiki!


the first feature adds Event handlers and event to the feeded class.
The GOAL : Extension :)

The partial method body can be declared and used to extend the SM.


      // DELEGATE  for :SpinningDoneEvent
        public delegate void SpinningDoneEventHandler(object sender, EventArgs e);
        // use to register event SpinningDoneEvent
        public event SpinningDoneEventHandler SpinningDoneEvent;
        // -------------SpinningDone------------
        // --------------------------------
        public void SpinningDone()
        {
            this.OnPreSpinningDone();
            context.SpinningDone();
            this.SpinningDoneEvent(this, new EventArgs());
            this.OnPostSpinningDone();
        }

        // Extension method for SpinningDone
        partial void OnPostSpinningDone();

        partial void OnPreSpinningDone();