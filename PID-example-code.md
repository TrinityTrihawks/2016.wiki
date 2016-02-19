     /*
     *  Example PID controller
     *
     * @author Jack Rausch
     */
     /*    public double errorCompute() {
    	// How long since we last calculated
    	double now = time.get();
    	double timeChange = now - lastTime;

    	// Compute all the working error variables
    	double error = Setpoint - Input;
    	errSum += (error * timeChange);
    	double dErr = (error - lastErr) / timeChange;

    	// Compute PID Output
    	Output = kp * error + ki * errSum
    			+ kd * dErr;

    	// Remember some variables for next time
    	lastErr = error;
    	lastTime = now;

    	return Output;
    }

    void SetTunings(double Kp, double Ki, double Kd) {
        kp = Kp;
        ki = Ki;
        kd = Kd;
    }
    // DO NOT DELETE THIS CODE EVER!!!!!
    */