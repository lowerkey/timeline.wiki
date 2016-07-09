Timeline is written in CoffeeScript. The immediate question is whether to work with CoffeeScript, a subset of JavaScript, or to work with the compiler output. Should you prefer working with the JavaScript, create a name for the code that is output from the CoffeeScript compiler. 

The file CoffeeScript.js contains multiple classes:
* MarkMaker
* CanvasDrawing

with the functions
* MarkMaker::constructor(range, nowX, nowT, minX, maxX)
* MarkMaker::prescale(val)
* MarkMaker::scale
* MarkMaker::tToX(t)
* MarkMaker::makeMarks(first, nextIncrement, classifier)
* MarkMaker::testSettings(first, nextIncrement, minDistance)
* MarkMaker::rangeTtoRangeX(dt)
* MarkMaker::testSettings(first, nextIncrement, minDistance)
# Does this gap cause a space?
* CanvasDrawing(canvasID, rangeID)
* CanvasDrawing::nextMinute(currentMinute)
* CanvasDrawing::firstHour(t)
* CanvasDrawing::nextHour(currentHour)
* CanvasDrawing::firstDay(minT)
* CanvasDrawing::nextDay(currentDay)
* CanvasDrawing::firstMonth(minT)
* CanvasDrawing::nextMonth(currentMonth)
* CanvasDrawing::classifier(t)
* CanvasDrawing::fitToWindow()
* CanvasDrawing::getNowX()
* CanvasDrawing::getNowX()
* CanvasDrawing::setNowX()
* CanvasDrawing::getCanvas()
* CanvasDrawing::drawLine()
* 


