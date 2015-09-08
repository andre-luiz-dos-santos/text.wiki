```lisp
(defun duplicate-line (number)
  "Duplicate line."
  (interactive "*p")
  (let ((p (point))
        (b (line-beginning-position 1))
        (e (line-end-position 1)))
    (atomic-change-group
      (save-excursion
        (dotimes (i (or number 1))
          (goto-char e)
          (open-line 1)
          (next-line 1)
          (insert (buffer-substring b e))))
      (forward-line (or number 1))
      (forward-char (- p b)))))

(defun duplicate-region (number begin end)
  "Duplicate region."
  (interactive "*pr")
  (atomic-change-group
    (save-excursion
      (dotimes (i (or number 1))
        (insert (buffer-substring begin end))))))

(defun duplicate-dwim (number)
  "Duplicate line or region."
  (interactive "*p")
  (if (use-region-p)
      (duplicate-region number
                        (region-beginning)
                        (region-end))
    (duplicate-line number)))
```

Sublime Text's key binding:

```lisp
(global-set-key (kbd "C-S-d") 'duplicate-line)
```
